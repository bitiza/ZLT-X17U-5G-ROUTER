# ZLT X17U: live platform and storage layout notes

Read-only field notes from one running ZLT X17U. They record the Linux view of the device's software, memory, filesystems, NAND partitions, and mounts. Values below are observations from this unit at one point in time; firmware updates and hardware revisions may change them.

## Device and firmware identity

The firmware's `/system/version` identifies the unit as **ZLT X17U**, `real_device: ZLT X17U`, and `model_type: ODU`.

| Field | Observed value |
| --- | --- |
| Firmware version | `4.1.25` (`usr`) |
| Hardware version string | `01090` |
| FOTA version | `1.3.0.14` |
| Build timestamp | `2026-01-27_18:03` |
| Linux hostname | `uis8520-1h31-nand` |
| Kernel | Linux `5.15.185` |
| CPU architecture | `aarch64` |
| CPU | 4 reported processors; ARM implementer `0x41`, part `0xd05` (Cortex-A55) |
| Distribution ID | `unisoc-tiny-distro-uboot22` |
| Distribution release | `uis8520-1h31-nand+unisoc-tiny-2.0+W26.05.2-18.03.17+user+native` |
| Distribution codename | `dunfell` |

`/system/version` also reports `Ubuntu 18.04.6 LTS`, while `/etc/os-release` identifies a `unisoc-tiny` Dunfell image. These are different vendor reporting fields; the image should not be described simply as an ordinary Ubuntu installation.

## Memory snapshot

At inspection time, `/proc/meminfo` reported:

| Metric | Value |
| --- | ---: |
| RAM total | 168,352 kB (about 164.4 MiB) |
| RAM free | 22,552 kB (about 22.0 MiB) |
| RAM available | 41,628 kB (about 40.7 MiB) |
| Swap total | 131,068 kB (about 128 MiB) |
| Swap free | 110,076 kB (about 107.5 MiB) |

`/proc/partitions` lists `zram0` with 131,072 1 KiB blocks, consistent with the configured compressed swap device.

## NAND partition map

`/proc/mtd` reports 13 MTD partitions. Every listed erase size is `0x20000` (128 KiB). Sizes are converted from the hexadecimal byte counts shown by the kernel.

| MTD | Name | Size |
| ---: | --- | ---: |
| 0 | `splloader` | 512 KiB |
| 1 | `gm_firmware` | 1,280 KiB (1.25 MiB) |
| 2 | `uboot` | 3,072 KiB (3 MiB) |
| 3 | `sml` | 768 KiB |
| 4 | `trustos` | 2,048 KiB (2 MiB) |
| 5 | `teecfg` | 768 KiB |
| 6 | `ubootbak` | 3,072 KiB (3 MiB) |
| 7 | `smlbak` | 768 KiB |
| 8 | `trustosbak` | 2,048 KiB (2 MiB) |
| 9 | `teecfgbak` | 768 KiB |
| 10 | `sysdump` | 768 KiB |
| 11 | `dumpstatus` | 256 KiB |
| 12 | `ubipac` | 496.25 MiB |

The listed partition sizes add to 512 MiB. `/proc/partitions` also exposes corresponding `mtdblock0` through `mtdblock12` devices, plus a `ubiblock_system` block device and a device-mapper `dm-0` root device.

### Boot arguments and verified root

`/proc/cmdline` selects `/sbin/init`, specifies `root=/dev/dm-0 rootfstype=squashfs ro`, and includes a device-mapper `verity` target. It also supplies an `mtdparts=sprd-nand:` map with the same partition names and sizes shown above, ending in `-(ubipac)`.

The command line contains a device serial number and verity hashes. Those per-unit values are intentionally omitted here. The observed command line also includes `ubi.mtd=11`, while the live MTD table names MTD 11 `dumpstatus` and MTD 12 `ubipac`. This apparent numbering mismatch is unresolved in this inspection; do not infer the UBI attachment target from the command line alone.

## Mounted filesystems and capacity

`df -h` reported this snapshot:

| Backing device | Mount point | Filesystem | Size | Used | Available | Use |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| `/dev/root` | `/` | SquashFS | 37.9 MiB | 37.9 MiB | 0 | 100% |
| `/dev/ubi0_userdata` | `/mnt/userdata` | UBIFS | 9.3 MiB | 80 KiB | 8.7 MiB | 1% |
| `/dev/ubi0_prodnv` | `/etc/productinfo` | UBIFS | 2.8 MiB | 24 KiB | 2.8 MiB | 1% |
| `/dev/ubi0_lcm_data` | `/lcm` | UBIFS | 175.9 MiB | 5.9 MiB | 170.1 MiB | 3% |
| `/dev/ubi0_userconfig` | `/mnt/user_config` | UBIFS | 2.8 MiB | 188 KiB | 2.6 MiB | 7% |
| `/dev/ubi0_userconfig_bak` | `/mnt/user_config_bak` | UBIFS | 2.8 MiB | 28 KiB | 2.8 MiB | 1% |
| `/dev/ubi0_productinfo` | `/productinfo` | UBIFS | 916 KiB | 32 KiB | 884 KiB | 3% |
| `/dev/ubi0_productinfo_bak` | `/productinfo_bak` | UBIFS | 916 KiB | 32 KiB | 884 KiB | 3% |
| `/dev/ubi0_wificalibration` | `/wificalibration` | UBIFS | 916 KiB | 24 KiB | 892 KiB | 3% |
| `/dev/ubi0_wificalibration_bak` | `/wificalibration_bak` | UBIFS | 916 KiB | 24 KiB | 892 KiB | 3% |
| `/dev/ubi0_log_data` | `/log_data` | UBIFS | 25.8 MiB | 736 KiB | 25.0 MiB | 3% |
| `tmpfs` | `/run` | tmpfs | 82.2 MiB | 128 KiB | 82.1 MiB | 1% |
| `tmpfs` | `/var/volatile` | tmpfs | 82.2 MiB | 4.5 MiB | 77.7 MiB | 5% |

The `100%` root figure is expected for the read-only SquashFS root and does not mean that the device's writable storage is full. `/home`, `/var`, and `/mnt/data` are overlay mounts backed by directories under `/mnt/userdata`; therefore their writes consume space from that shared 9.3 MiB userdata filesystem.

The `mount` output marks `/` read-only and shows the UBIFS/overlay mounts as read-write. Several UBIFS mounts include `assert=read-only` as a filesystem option; this report records the mount flags as observed and does not interpret that option as proof of a read-only mount.

## Directory layout observed

The root directory includes the standard `/bin`, `/sbin`, `/etc`, `/lib`, `/usr`, `/dev`, `/proc`, `/sys`, `/run`, `/var`, and `/tmp` trees, plus device-specific `/lcm`, `/log_data`, `/productinfo`, `/productinfo_bak`, `/wificalibration`, and `/wificalibration_bak` mount points. `/boot` was empty in the live listing. `/system` contains vendor version metadata and configuration; `/mnt` contains `data`, `media`, `udisk`, `user_config`, `user_config_bak`, and `userdata` directories.

The `/lcm` mount is part of the observed storage layout. Its directory contents are excluded from this report because they do not represent a clean system-default inventory. No contents of product information, user configuration, calibration, or log files are included.

## Read-only reproduction

On a device you own or are authorized to inspect, use its documented local shell and capture only the following ordinary Linux metadata:

```sh
uname -a
cat /etc/os-release
cat /system/version
cat /proc/cmdline
cat /proc/mtd
cat /proc/partitions
cat /proc/filesystems
df -h
mount
ls -la /
ls -la /mnt
ls -la /boot
grep -E '^(MemTotal|MemFree|MemAvailable|SwapTotal|SwapFree):' /proc/meminfo
```

These commands inspect the running filesystem and kernel's exported metadata. They do not read raw NAND partitions or use the device's native storage protocol. Before publishing, redact serials, IMEI/IMSI values, Wi-Fi details, public or private network identifiers, verity hashes, credentials, and internal source-control or issue-tracker references. Do not publish complete raw output from `/system/version` or `/proc/cmdline` without reviewing it for per-device and internal build data.

## Scope and confidence

This is a single-device snapshot collected on 2026-09-20. Firmware identity, MTD table, mount layout, capacity, memory, and CPU fields are directly observed. The explanation of overlay storage follows the mount output. NAND geometry beyond the MTD partition and erase-size fields, physical flash health, bad-block counts, UBI wear, and the `ubi.mtd` numbering mismatch were not established here.

No native partition read or write operation, firmware extraction, erase, flash, or configuration change was performed for this report. No firmware dumps or personal/device-specific identifiers are included.

## Safety note

Do not expose device management services to the public internet. Use an isolated network for administration and disclose access-control weaknesses privately to the vendor or responsible operator. This repository intentionally omits connection details and access instructions.
