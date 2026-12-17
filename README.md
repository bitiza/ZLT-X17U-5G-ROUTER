# ZLT X17U: live platform and storage layout notes

Read-only field notes from running ZLT X17U units. They record the Linux view of the device's software, memory, filesystems, NAND partitions, UBI volumes, and mounts. Two observations are preserved here: the original 2026-09-20 snapshot of firmware `4.1.25` (kernel `5.15.185`), and a 2026-12-17 comparison capture from a newer build (kernel `5.15.206`). The later differences are summarized in [2026-11 build comparison](#2026-11-build-comparison-captured-2026-12-17); the sections below otherwise describe the original `4.1.25` snapshot. Firmware updates and hardware revisions may change these values.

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

## 2026-11 build comparison (captured 2026-12-17)

A second read-only shell capture from a newer X17U build was collected on 2026-12-17. The supplied output did not include `/system/version`, so the newer vendor firmware string was not recorded; the kernel build date identifies the image.

| Field | Original snapshot | Newer build |
| --- | --- | --- |
| Kernel | `5.15.185 #1 SMP PREEMPT Tue Jan 27 10:30:01 UTC 2026` | `5.15.206 #1 SMP PREEMPT Sat Nov 7 12:14:56 UTC 2026` |
| Hostname / architecture | `uis8520-1h31-nand` / `aarch64` | unchanged |
| Vendor firmware string | `4.1.25`, build `2026-01-27_18:03` | not captured |
| MTD partitions | 13 partitions, 128 KiB erase size | unchanged |
| UBI volume count / IDs / names | 29 volumes, IDs 0-28 | unchanged |
| Mount points | 10 UBIFS mounts plus overlays | unchanged |

### UBI geometry and volume-size rebalance

The newer capture reported a single UBI device, `ubi0`, attached to `mtd_num=12` (`ubipac`), with 3,970 physical eraseblocks, 0 bad PEBs, 80 PEBs reserved for bad-block handling, 131,072-byte PEBs, 126,976-byte LEBs, and 2,048-byte minimum I/O. All 29 volume names and IDs were unchanged, but the reserved sizes were rebalanced:

| Volume IDs | Volume(s) | Earlier 4.1.25 build | Newer build | Change |
| --- | --- | --- | --- | --- |
| 0, 1 | `userconfig`, `userconfig_bak` | 42 LEBs / 5,332,992 bytes each | 83 LEBs / 10,539,008 bytes each | +41 LEBs each |
| 2, 3, 4, 5 | `productinfo`, `productinfo_bak`, `wificalibration`, `wificalibration_bak` | 25 LEBs / 3,174,400 bytes each | 42 LEBs / 5,332,992 bytes each | +17 LEBs each |
| 28 | `lcm_data` | 1,589 LEBs / 201,764,864 bytes | 1,439 LEBs / 182,718,464 bytes | -150 LEBs |

All other UBI volumes kept the same reserved LEB counts. The changes balance to zero net LEBs: capacity moved from `lcm_data` into the configuration, product-information, and calibration volumes.

The newer boot log shows the UBIFS filesystems inside some enlarged volumes still reporting the older UBIFS maximum LEB counts (for example, `userconfig` reports a maximum of 42 LEBs while its UBI volume now has 83 LEBs). The resize is therefore visible at the UBI volume level; the contained UBIFS filesystems were not observed to have expanded during that boot. Backup and restore tooling must use the new volume extents rather than assuming the 4.1.25 sizes.

### Verified root and dm-verity changes

The root construction is unchanged: `/dev/dm-0` is a read-only SquashFS root verified through `/dev/ubiblock_system` from the named `system` UBI volume (`ubi0:24`), and the `system` volume remains 496 LEBs / 62,980,096 bytes. The dm-verity parameters inside the image changed:

| Field | Earlier 4.1.25 build | Newer build |
| --- | ---: | ---: |
| dm-verity target sectors | 77,320 | 73,848 |
| Protected data bytes | 39,587,840 | 37,810,176 |
| Data/hash blocks | 9,665 | 9,231 |
| FEC start / blocks | 9,750 / 9,750 | 9,313 / 9,313 |

The verified root image shrank by 1,777,664 bytes (about 1.69 MiB; 434 4-KiB blocks). The root hash changed and the salt remained the same; the actual hashes are intentionally omitted here. As with the original snapshot, this is a read-only observation and does not establish a safe method for replacing the verified root image.

### New boot-log observations

The newer filtered kernel log recorded:

- `ubi0` first tried to attach `mtd11` (`dumpstatus`), failed with error `-22` / `layout volume was not found`, and then attached `mtd12` (`ubipac`). This matches the previously noted `ubi.mtd=11` versus `ubi.mtd=ubipac` mismatch and is not necessarily a regression.
- `squashfs: Unknown parameter 'remount'`.
- The UBI block layer reported `can't open volume on system_a` / `system_b`, then created `ubiblock_system` from `ubi0:24(system)`; the root still mounted successfully.
- Each mounted UBIFS volume reported `recovery needed` followed by `recovery completed` and mounted successfully.

No earlier dmesg baseline was available for comparison, so these messages are recorded as observations rather than proven new regressions.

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
ubininfo -a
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

The original snapshot was collected on 2026-09-20; the comparison capture was collected on 2026-12-17. For the original snapshot, firmware identity, MTD table, mount layout, capacity, memory, and CPU fields were directly observed. The explanation of overlay storage follows the mount output. The `ubi.mtd` numbering mismatch was unresolved there.

The 2026-12-17 capture adds the newer kernel build, confirmation that the MTD table and mount layout were unchanged, UBI geometry and per-volume reserved sizes, and filtered boot-log messages. It did not include `/system/version`, `df`, memory, or CPU metadata, so the newer vendor firmware string and those fields remain unrecorded. No native partition read or write operation, firmware extraction, erase, flash, or configuration change was performed for either report. No firmware dumps or personal/device-specific identifiers are included.

## Safety note

Do not expose device management services to the public internet. Use an isolated network for administration and disclose access-control weaknesses privately to the vendor or responsible operator. This repository intentionally omits connection details and access instructions.
