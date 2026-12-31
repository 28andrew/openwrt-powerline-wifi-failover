# Powerline Ethernet with Wi-Fi backup for PoE cameras (OpenWrt)

A Raspberry Pi 4 running OpenWrt connects a remote PoE camera switch to the main
network. Camera traffic normally goes over **powerline Ethernet**. If the
powerline link fails, the Pi moves the cameras to **Wi-Fi** in about 10-13
seconds, and moves them back once the powerline is stable again.

The cameras keep the same static IP addresses on both paths, so the NVR needs no
changes.

```mermaid
flowchart LR
    R[Main router] --- P1[Powerline adapter]
    P1 -. house wiring .- P2[Powerline adapter]
    P2 ---|eth0, primary| PI[Raspberry Pi 4<br/>OpenWrt]
    R -. Wi-Fi, backup .- PI
    PI ---|eth1, USB NIC| SW[PoE switch]
    SW --- C1[Camera 1]
    SW --- C2[Camera 2]
    SW --- C3[Camera 3]
    R --- N[NVR]
```

## How it works

| | Normal (`WIRED`) | Backup (`WIFI`) |
|---|---|---|
| Path | `eth0` and `eth1` bridged in `br-lan` | `eth0` removed from the bridge; `relayd` relays `br-lan` to Wi-Fi |
| `relayd` | stopped | one supervised instance |
| Loop protection | nftables drops routed bridge-to-Wi-Fi traffic | only one path is attached |

Wi-Fi clients can't normally be bridged at layer 2, so the backup path uses
`relayd` (proxy ARP plus routing) instead of a bridge.

The controller, [`camfailover`](files/usr/sbin/camfailover), is one BusyBox shell
script run by procd:

- **Detecting failure:** every 3 s it sends an ARP probe to the router through the
  powerline side. Three failed checks in a row trigger the switch. It stays on
  the powerline if Wi-Fi isn't ready.
- **Switching back:** needs 30 s of continuous success. That doubles, up to 32x,
  if the powerline keeps flapping.
- **Watching the backup path:** checks `relayd`'s rules and routes, pings a camera
  through it, and makes a TCP request over Wi-Fi. Failures lead to a `relayd`
  restart, then a Wi-Fi reconnect or driver reload.
- **USB NIC faults:** resets only that adapter, and only when there is evidence
  that the adapter is at fault.
- **Reboots:** a last resort for local faults. At most 2 a day, at least 6 h apart,
  and never because the router or internet is down.
- **If the controller stops cleanly:** the plain wired bridge is restored. If it
  hangs, a procd watchdog restarts it.

## Hardware

- Raspberry Pi 4 (built-in Ethernet and Wi-Fi)
- USB Ethernet adapter with an RTL8153 chip
- A pair of powerline adapters
- PoE switch and cameras with static IPs

Built on OpenWrt 25.12 (`bcm27xx/bcm2711`). The Wi-Fi workarounds are specific to
the Pi's `brcmfmac` driver, so other Wi-Fi hardware will need changes.

## What's in here

| Path | Purpose |
|---|---|
| `files/usr/sbin/camfailover` | failover controller and command-line tool |
| `files/etc/init.d/camfailover` | service, crash respawn and hang watchdog |
| `files/etc/hotplug.d/*/95-camfailover` | wakes the controller on network events |
| `files/usr/libexec/camhealth/`, `files/etc/init.d/camhealth` | HTTP health endpoints |
| `files/etc/nftables.d/90-camhealth.nft` | limits the health port to Tailscale |
| `files/etc/init.d/tailscale`, `files/usr/sbin/tailscale-official-update` | optional: official Tailscale build with delayed auto-updates and rollback |
| `files/etc/rc.local` | clears the `/boot` "not properly unmounted" flag after power cuts |
| `files/etc/sysupgrade.conf` | keeps all of this across firmware upgrades |
| `config-examples/` | `/etc/config` examples with placeholder values |

## Install

These steps are written from a working system. They haven't been replayed on a
blank Pi, so **keep a second way in** (serial, HDMI or a laptop on `192.168.2.x`)
and take a backup first with `sysupgrade -b /tmp/backup.tar.gz`.

1. Install packages:
   ```sh
   apk update
   apk add relayd luci-proto-relay iputils-arping iw-full kmod-usb-net-rtl8152 dosfstools ca-bundle
   /etc/init.d/relayd stop; /etc/init.d/relayd disable
   ```
2. Merge `config-examples/` into `/etc/config/`. Change every line marked
   `CHANGE`. Don't overwrite your existing files blindly.
3. Copy the controller from your computer:
   ```sh
   cd files
   tar -cf - usr/sbin/camfailover etc/init.d/camfailover etc/hotplug.d | ssh root@PI 'tar -xf - -C /'
   ```
   Merge `etc/rc.local` and `etc/sysupgrade.conf` by hand.
4. Reboot, confirm that the cameras work over the wired bridge, then start it:
   ```sh
   camfailover enable
   camfailover status
   ```
5. Test the backup path: `camfailover simulate wired-fail 120`

### Optional: Tailscale and health checks

The health endpoints listen only on the Pi's Tailscale address, so they need
Tailscale. The included service runs Tailscale's official static build, unpacked
to RAM because the binaries would nearly fill the Pi's writable flash.

If you skip Tailscale, failover is unaffected, but `camfailover status` will always say
`healthy: 0` with `tailscaled-down`. To avoid that, remove the `tailscaled` check from
`res_check` in the controller.

1. Install the TUN driver with `apk add kmod-tun`. Copy
   `config-examples/tailscale`, `etc/init.d/tailscale`, `etc/init.d/camhealth`,
   `etc/nftables.d/90-camhealth.nft`, `usr/libexec/camhealth/` and
   `usr/sbin/tailscale-official-update` to the Pi.
2. Provide the first build. The updater needs an existing one to roll back to:
   ```sh
   V=X.Y.Z   # current stable version from https://pkgs.tailscale.com/stable/
   D=/usr/lib/tailscale-official; mkdir -p $D
   wget -O $D/current.tgz https://pkgs.tailscale.com/stable/tailscale_${V}_arm64.tgz
   sha256sum $D/current.tgz    # compare with the checksum on that page
   sha256sum $D/current.tgz | cut -d' ' -f1 > $D/current.sha256
   echo $V > $D/current.version
   ```
3. Start everything:
   ```sh
   /etc/init.d/tailscale enable; /etc/init.d/tailscale start; tailscale up
   /etc/init.d/firewall restart
   /etc/init.d/camhealth enable; /etc/init.d/camhealth start
   ```
4. For weekly auto-updates, add the line in `files/etc/crontabs/root` to the Pi's
   crontab. New releases wait 7 days before they are installed.

| URL | 200 means |
|---|---|
| `http://TAILSCALE_IP:8099/health` | the camera path works, on either link |
| `http://TAILSCALE_IP:8099/powerline` | powerline in use (503 = on Wi-Fi backup) |
| `http://TAILSCALE_IP:8099/live` | the Pi is reachable |

These work well as Uptime Kuma monitors.

## Everyday commands

```sh
camfailover status                      # mode, links, cameras, recent events
camfailover history 50                  # recent events (kept in RAM)
camfailover force wifi 10               # use Wi-Fi for 10 minutes
camfailover auto                        # back to automatic
camfailover simulate wired-fail 120     # pretend the powerline failed
camfailover disable                     # stop and go back to a plain wired bridge
```

To add a camera, add a `list camera` line in `/etc/config/camfailover` and run
`/etc/init.d/camfailover restart`.

## Lessons learned

These took the longest to find:

- **The Pi's Wi-Fi chip answers ARP by itself.** The `brcmfmac` firmware's ARP
  offload discards ARP requests for any address that isn't the Pi's, and those are
  exactly the ones `relayd` has to answer. The NVR lost cameras for 1-10 s every
  10-20 s. The controller turns offload off with a vendor command (this needs
  `iw-full`) and keeps checking, because the driver turns it back on.
- **Promiscuous mode also disables ARP offload, but it isn't safe here.** Twice, all
  non-ICMP traffic over Wi-Fi stopped for about 13 minutes shortly after it was
  turned on. It's now only a last resort.
- **Ping isn't enough of a health check.** ARP and ping kept working while all TCP
  over Wi-Fi was dead, so there is a TCP probe as well.
- **The Pi's Wi-Fi often gets stuck at boot.** Reloading the driver fixes it. Turning
  the radio off and on doesn't.
- **The RTL8153 stalled on the Pi's USB 3 port** (`r8152: Rx status -75`), so it is
  held at USB 2.0, which is plenty for a few cameras.
- **Set the radio to the band your network uses.** With `band=5g` left over from an
  old setup, the Pi couldn't see its 2.4 GHz network after a drop.
- **Other devices remember the wrong MAC after switching back.** During backup, camera
  IPs map to the Pi's MAC. The controller briefly borrows `announce_ip` so devices
  announce their real MACs again. On a Linux NVR this also helps:
  ```
  # /etc/sysctl.d/90-camerabridge.conf (use your LAN interface instead of eth0)
  net.ipv4.neigh.eth0.base_reachable_time_ms = 5000
  net.ipv4.neigh.eth0.delay_first_probe_time = 1
  ```

## Limits

- Both paths end at the same router. If it restarts, the cameras are cut off until
  it returns.
- There is a short gap at each switch: in a simulated 3-minute failover, about 8 s
  going to Wi-Fi and 7 s coming back.
- Some routers report an "IP conflict" during backup, because the Pi answers for the
  cameras. That is expected.
- The camera port is part of your LAN, and this repo includes no access control for
  it. Secure outdoor cable runs with your switch, router or a separate VLAN.

## License note

`files/etc/init.d/tailscale` is a modified version of OpenWrt's Tailscale package
script (Copyright 2020 Google LLC, 2021 CZ.NIC) under the
[Apache License 2.0](LICENSES/Apache-2.0.txt).
