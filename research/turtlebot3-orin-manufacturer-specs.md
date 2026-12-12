# TurtleBot3 (Pi 4B) and Jetson Orin Nano: manufacturer-documented setups

Researched 2026-12-12 from primary sources only. Every value carries a URL. Where a source is silent or ambiguous, the text says so.

## Summary table

| Device | Field | Value | Source |
|---|---|---|---|
| TurtleBot3 Burger / Waffle Pi | SBC | Raspberry Pi 4 Model B, standard since September 2021 | https://emanual.robotis.com/docs/en/platform/turtlebot3/features/ |
| TurtleBot3 (both) | Ubuntu + ROS 2, newest official | Ubuntu Server 24.04.2 LTS (64-bit) + ROS 2 Jazzy | https://emanual.robotis.com/docs/en/platform/turtlebot3/sbc_setup/ |
| TurtleBot3 (both) | Ubuntu + ROS 2, older official | Ubuntu Server 22.04.5 LTS + ROS 2 Humble | https://emanual.robotis.com/docs/en/platform/turtlebot3/sbc_setup/ |
| TurtleBot3 (both) | Pi 4B RAM as shipped | Not stated by ROBOTIS. The e-Manual is silent. Pi 4B itself comes in 1/2/4/8 GB. Resellers list 2 GB and 4 GB kits (not primary) | https://emanual.robotis.com/docs/en/platform/turtlebot3/features/ ; https://pip-assets.raspberrypi.com/categories/545-raspberry-pi-4-model-b/documents/RP-008341-DS/raspberry-pi-4-datasheet |
| TurtleBot3 (both) | LDS | LDS-02 (360 degree laser distance sensor) | https://emanual.robotis.com/docs/en/platform/turtlebot3/features/ |
| TurtleBot3 (both) | Controller | OpenCR1.0, 32-bit Cortex-M7 at 216 MHz | https://emanual.robotis.com/docs/en/platform/turtlebot3/features/ |
| TurtleBot3 Burger | Camera | None | https://emanual.robotis.com/docs/en/platform/turtlebot3/features/ |
| TurtleBot3 Waffle Pi | Camera | Raspberry Pi Camera Module v2.1 | https://emanual.robotis.com/docs/en/platform/turtlebot3/features/ |
| Jetson Orin Nano | Newest officially supported JetPack | JetPack 7.2.2 (L4T / Jetson Linux 39.2.2), Ubuntu 24.04 | https://developer.nvidia.com/embedded/jetpack-archive ; https://developer.nvidia.com/embedded/jetpack/downloads/archive-7.2.md |
| Jetson Orin Nano | JetPack 6.x line | JetPack 6.2.3 = L4T 36.5.2 (Ubuntu 22.04 rootfs) | https://developer.nvidia.com/embedded/jetpack-archive ; https://forums.developer.nvidia.com/t/jetpack-6-2-brings-super-mode-to-nvidia-jetson-orin-nano-and-jetson-orin-nx-modules/320343 |
| Jetson Orin Nano | JetPack 7.x support | Yes from JetPack 7.2 (L4T 39.2, released 2026-06-02). Not in 7.0 or 7.1 | https://developer.nvidia.com/embedded/jetpack-archive ; https://developer.nvidia.com/embedded/jetpack/downloads/archive-7.2.md |
| ROS 2 Jazzy | Platform | Ubuntu 24.04 (Noble), arm64 Tier 1 | https://github.com/ros-infrastructure/rep/blob/master/rep-2000.rst |
| ROS 2 Humble | Platform | Ubuntu 22.04 (Jammy), arm64 Tier 1 | https://github.com/ros-infrastructure/rep/blob/master/rep-2000.rst |
| K3s | Min hardware | Server 2 cores / 2 GB RAM; agent 1 core / 512 MB | https://docs.k3s.io/installation/requirements |
| Pi 4B + Ubuntu | Memory cgroup | Append `cgroup_memory=1 cgroup_enable=memory` to `/boot/firmware/cmdline.txt` if the memory controller is absent | https://docs.k3s.io/installation/requirements ; https://canonical.com/microk8s/docs/install-raspberry-pi |

## 1. TurtleBot3 Burger and Waffle Pi

### Ubuntu and ROS 2

The ROBOTIS e-Manual SBC setup page lists three official Raspberry Pi setups (https://emanual.robotis.com/docs/en/platform/turtlebot3/sbc_setup/):

| ROS | Ubuntu image named on the page |
|---|---|
| ROS 2 Jazzy Jalisco | Ubuntu Server 24.04.2 LTS (64-bit), "supports RPi 3/4/400" |
| ROS 2 Humble Hawksbill | Ubuntu Server 22.04.5 LTS (64-bit), "supports RPi 3/4/400" |
| ROS 1 Noetic | Ubuntu 20.04 prebuilt image, for Pi 3B+ and Pi 4B |

The page is the same for Burger and Waffle Pi. The newest official setup is Jazzy on Ubuntu 24.04.2.

The quick-start page confirms the pairs as "tested on Ubuntu 22.04 running ROS 2 Humble" and "tested on Ubuntu 24.04 running ROS 2 Jazzy" (https://emanual.robotis.com/docs/en/platform/turtlebot3/quick-start/). The remote PC uses the same pairing.

Ambiguity: the overview page says full support for Humble, with Jazzy and Gazebo Sim support to "expand" in "Q2" (https://emanual.robotis.com/docs/en/platform/turtlebot3/overview/). The setup pages already document Jazzy, so Jazzy is treated as official. Several pages also carry a notice that the e-Manual is moving to "ROBOTIS Docs", so URLs may change.

The Noetic page says its image "may not [be] compatible" with a Pi 4B with 8 GB RAM. The Humble and Jazzy sections state no RAM requirement.

### Pi 4B RAM as shipped

ROBOTIS is silent. The features page says "Raspberry Pi 4" in the SBC row and "The Raspberry Pi 4 Model B has been included as standard since 2021 September" (https://emanual.robotis.com/docs/en/platform/turtlebot3/features/). No RAM figure appears on the features, overview, quick-start, compatible-devices or SBC setup pages. The Raspberry Pi datasheet says the Pi 4B "is available with 1, 2, 4, or 8 gigabytes" (https://pip-assets.raspberrypi.com/categories/545-raspberry-pi-4-model-b/documents/RP-008341-DS/raspberry-pi-4-datasheet), so the datasheet does not pin the kit value either. Reseller listings (not primary) show 2 GB and 4 GB kit variants. Treat RAM as 2 GB or 4 GB depending on kit, and verify with `free -m` on the device. Plan for 2 GB as the worst case.

### Devices and Burger vs Waffle Pi

Source for all rows: https://emanual.robotis.com/docs/en/platform/turtlebot3/features/

| Item | Burger | Waffle Pi |
|---|---|---|
| SBC | Raspberry Pi 4 | Raspberry Pi 4 |
| MCU board | OpenCR1.0, Cortex-M7 216 MHz, IMU, 3 RS485 + 3 TTL DYNAMIXEL ports | same |
| LDS | LDS-02 (replaced LDS-01 in 2022) | LDS-02 |
| Camera | none | Raspberry Pi Camera Module v2.1 |
| Actuators | XL430-W250 | XM430-W210 |
| Remote controller | none | RC-100B + BT-410 |
| Max speed | 0.22 m/s, 2.84 rad/s | 0.26 m/s, 1.82 rad/s |
| Payload | 15 kg | 30 kg |
| Size (L x W x H) | 138 x 178 x 192 mm | 281 x 306 x 141 mm |
| Weight | 1 kg | 1.8 kg |
| Operating time | about 2 h 30 min | about 2 h |

The original "Waffle" (Intel Joule 570x) is discontinued per the same page, so "Waffle" in practice means Waffle Pi. The camera is described at https://emanual.robotis.com/docs/en/platform/turtlebot3/appendix_raspi_cam/ (Camera Module v2, Sony IMX219). Older units may still carry an LDS-01; the e-Manual's `LDS_MODEL` setting accepts LDS-01 or LDS-02.

## 2. Jetson Orin Nano

NVIDIA's JetPack archive (https://developer.nvidia.com/embedded/jetpack-archive) lists:

| JetPack | L4T / Jetson Linux | Orin Nano supported |
|---|---|---|
| 7.2.2 | 39.2.2 | Yes ("Jetson Orin Family") |
| 7.2.1 | 39.2.1 | Yes |
| 7.2 | 39.2 | Yes |
| 7.1 | 38.4 | No (Thor, T5000, T4000 only) |
| 7.0 | 38.2 / 38.2.1 | No (Thor, T5000 only) |
| 6.2.3 | 36.5.2 | Yes |
| 6.2.2 | 36.5.0 | Yes |
| 6.2.1 | 36.4.4 | Yes |
| 6.2 | 36.4.3 | Yes |
| 6.1 / 6.0 | 36.4 / 36.3 | Yes |

- Ubuntu: JetPack 7.2 is Jetson Linux 39.2, kernel 6.8, Ubuntu 24.04 rootfs (https://developer.nvidia.com/embedded/jetpack/downloads/archive-7.2.md ; Jetson Linux 39.2 release notes, https://docs.nvidia.com/jetson/archives/r39.2/ReleaseNotes/Jetson_Linux_Release_Notes_r39.2.pdf). The JetPack 6.x line is Jetson Linux 36.x with an Ubuntu 22.04-based rootfs (JetPack 6.2 announcement, https://forums.developer.nvidia.com/t/jetpack-6-2-brings-super-mode-to-nvidia-jetson-orin-nano-and-jetson-orin-nx-modules/320343). The archive page itself shows no Ubuntu column.
- JetPack 7.x and Orin Nano: yes, since JetPack 7.2 (Jetson Linux 39.2, dated 2026-06-02 on the archive page). The 7.2 page lists "Adds support for the Jetson Orin product family within JetPack 7 releases" as a highlight, and the table above shows 7.0 and 7.1 without Orin. The 39.2 release notes say the release "supports the NVIDIA Jetson Thor and Jetson Orin platforms".
- Orin Nano 7.2 install notes: no SD card image from 7.2, use the ISO on a USB stick; the ISO needs the QSPI capsule update (press "y") on older firmware; ISO-updated Orin Nano units stay in their previous power profile and do not default to Super mode, so flash from a Linux host or SDK Manager for Super (Jetson Linux 39.2 release notes, issues 6266271 and 6279443; quick start at https://docs.nvidia.com/jetson/orin-nano-devkit/user-guide/latest/quick_start.html, which covers JetPack 7.2.1).
- Memory: Orin Nano modules come as 4 GB and 8 GB. The JetPack 6.2 release notes list power modes for both (https://docs.nvidia.com/jetson/jetpack/6.2/release-notes/index.html). The dev kit user guide quick start states no RAM. The kit is normally the 8 GB module (NVIDIA developer blog, https://developer.nvidia.com/blog/develop-ai-powered-robots-smart-vision-systems-and-more-with-nvidia-jetson-orin-nano-developer-kit).

## 3. K3s on each device

### Common

- K3s minimum: server 2 cores and 2 GB RAM; agent 1 core and 512 MB. K3s recommends an external SSD on ARM/Pi because "etcd is write intensive; SD cards and eMMC cannot handle the IO load" (https://docs.k3s.io/installation/requirements). The HA docs repeat the SD-card warning (https://docs.k3s.io/datastore/ha-embedded).
- Turn off `ufw`, as recommended on the requirements page. K3s bundles iptables 1.8.8 (https://docs.k3s.io/known-issues).
- Time sync: the K3s docs are silent. The requirements, known-issues, advanced and HA pages say nothing on NTP, clock skew or RTC. The K3s pages give no requirement either way.
- RAM headroom alongside ROS 2: no manufacturer figure exists. ROBOTIS, NVIDIA and K3s publish no ROS 2 memory budget. The only hard numbers are the K3s minimums above and the device RAM, so measure it. With a 2 GB Pi, a K3s server (2 GB minimum) leaves nothing for ROS 2. A Pi agent (512 MB minimum) is the realistic role.

### Raspberry Pi 4B with Ubuntu Server 24.04 / 22.04

- Memory cgroup flags: K3s documents `cgroup_memory=1 cgroup_enable=memory` appended to `/boot/firmware/cmdline.txt` for Raspberry Pi OS (https://docs.k3s.io/installation/requirements). The K3s page does not give an Ubuntu-specific path. Canonical documents the same file for Ubuntu 24.04 LTS and earlier, `/boot/firmware/current/cmdline.txt` on Ubuntu 25.10 and 26.04+, says recent Ubuntu for Pi usually has memory cgroups on by default, and gives the check `grep memory /sys/fs/cgroup/cgroup.controllers` (https://canonical.com/microk8s/docs/install-raspberry-pi). Edit only if `memory` is missing, then reboot. The flags go on one line with the existing arguments.
- vxlan module: K3s says Ubuntu 21.10 to 23.10 needs `linux-modules-extra-raspi`; this is not needed on Ubuntu 24.04 and later (https://docs.k3s.io/installation/requirements). Ubuntu 22.04 on a Pi is not in that window per the text, so check it on the device.
- Time sync: the Pi 4B has no battery-backed RTC. The Raspberry Pi 4B datasheet has no RTC feature (https://pip-assets.raspberrypi.com/categories/545-raspberry-pi-4-model-b/documents/RP-008341-DS/raspberry-pi-4-datasheet), while the Pi 5 documentation describes an on-board RTC with a battery connector (https://www.raspberrypi.com/documentation/computers/raspberry-pi.html). Absence of an RTC on the Pi 4B is therefore inferred from silence, not stated. No primary source gives K3s-specific time guidance. Ensure NTP (for example systemd-timesyncd) is reachable at boot; a wrong clock can make certificate validity checks fail. That last point is general TLS behaviour, not a K3s doc claim.
- Storage: SD card is discouraged for the K3s server datastore (see Common).

### Jetson Orin Nano with JetPack 6.x (Ubuntu 22.04) or 7.2 (Ubuntu 24.04)

- Memory cgroups: the K3s docs name no Jetson requirement and say nothing about Jetson at all (https://docs.k3s.io/installation/requirements, https://docs.k3s.io/advanced). I found no NVIDIA page stating the kernel command line needs extra cgroup flags. Verify with `cat /sys/fs/cgroup/cgroup.controllers` on the device.
- containerd on L4T: K3s auto-detects the NVIDIA container runtime and adds runtimes to its containerd config; Pods then need `runtimeClassName: nvidia` unless `--default-runtime` is set (https://docs.k3s.io/advanced#nvidia-container-runtime-support). That K3s section never mentions Jetson or Tegra, and its install steps are for discrete GPUs (`nvidia-headless` driver packages), so they do not map directly onto L4T.
- NVIDIA staff on the developer forum (JetPack 6 on AGX Orin) say `nvidia-container-cli` does not work on Jetson iGPU and that GPU injection under containerd goes through CDI. The workaround that worked: `nvidia-ctk cdi generate --output=/etc/cdi/nvidia.yaml --mode=csv`, then `nvidia-ctk runtime configure --runtime=containerd --nvidia-set-as-default`, plus a manual `nvidia.com/gpu.present=true` node label for the device plugin (https://forums.developer.nvidia.com/t/jetpack-6-3-containerd-and-kubernetes/296483). This is a forum thread from 2024 and the poster said the documentation was lacking. I did not find an official NVIDIA Jetson page that documents it, and I did not check whether JetPack 7.2 changed it. The Jetson Linux 39.2 release notes list NVIDIA Container Toolkit 1.19 with the ISO image (https://developer.nvidia.com/embedded/jetpack/downloads/archive-7.2.md). Treat all of this as unverified on the Orin Nano until tested.
- Docker is the documented path on Jetson. K3s defaults to its bundled containerd, and the docs warn the Docker snap causes problems (https://docs.k3s.io/known-issues).
- K3s server on the Orin: no source forbids it. The Orin Nano has 4 GB or 8 GB, above the 2 GB server minimum, but the GPU shares that memory (unified memory), so a 4 GB module has little room beside a server and ROS 2. Neither NVIDIA nor K3s gives a figure. Keep the datastore on NVMe: the dev kit boots from microSD or NVMe, and the K3s docs advise against SD for etcd (https://docs.k3s.io/installation/requirements). The 7.2 ISO install flow targets USB, per the quick start.
- Time sync: no NVIDIA or K3s source addresses it. The Jetson docs retrieved here do not say whether the Orin Nano dev kit keeps time across power-off. Treat as unknown; configure NTP.

## 4. Decision rule: shared Ubuntu and ROS distro

- ROBOTIS officially supports Pi 4B setups on Ubuntu 24.04.2 + Jazzy and Ubuntu 22.04.5 + Humble. NVIDIA officially supports the Orin Nano on JetPack 7.2.x (Ubuntu 24.04) and JetPack 6.x (Ubuntu 22.04).
- REP 2000 lists Jazzy as targeting Ubuntu 24.04 with arm64 Tier 1 and Humble as targeting Ubuntu 22.04 with arm64 Tier 1 (https://github.com/ros-infrastructure/rep/blob/master/rep-2000.rst), so both pairings are consistent with both manufacturers.
- Newest on both devices: **Ubuntu 24.04 with ROS 2 Jazzy**. The Orin needs JetPack 7.2 or later (L4T 39.2+). Ubuntu 22.04 with Humble is the shared fallback, on JetPack 6.x. Kilted (Ubuntu 24.04, ends November 2026 per REP 2000) is not in the ROBOTIS pages, so it is not a candidate.
- Caveats: Jazzy on TurtleBot3 is described as expanding support on the overview page; JetPack 7.2 is only about six months old, and the container-runtime guidance above was gathered for JetPack 6.
