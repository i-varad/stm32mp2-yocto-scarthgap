# STM32MP2 OpenSTLinux Scarthgap Yocto Builds

Yocto Project `scarthgap` builds for the `stm32mp2` target `openstlinux-weston` compiled inside a `crops/poky:ubuntu-22.04` docker container. 
(using docker because my host os is not validated for yocto build env)

A clean build `st-image-core` and an incremental graphical build `st-image-weston` reusing `sstate-cache`, along with build configurations, artifact listings, FlashLayout maps, and `buildstats` profiling.

## Build Summary

| Stats                                         | `st-image-core`                                 | `st-image-weston`                          |
| --------------------------------------------- | ----------------------------------------------- | ------------------------------------------ |
| **Build**                                     | Clean build (2 runs, resumed after fetch stall) | Incremental build (reusing `sstate-cache`) |
| **Time**                                      | `3h 09m` (`11,340.13 s`)                        | `49m 54s` (`2,994.28 s`)                   |
| **Full Rootfs (`.rootfs.ext4`)**              | `450 MiB`                                       | `996 MiB`                                  |
| **Splitted Rootfs (`.splitted-rootfs.ext4`)** | `301 MiB`                                       | `753 MiB`                                  |
| **Splitted Bootfs / Vendorfs / Userfs**       | `27 MiB` / `48 MiB` / `32 MiB`                  | `27 MiB` / `48 MiB` / `84 MiB`             |
| **Artifacts & Proof**                         | [st-image-core/](st-image-core/)                | [st-image-weston/](st-image-weston/)       |

## Environment & Target Specification

| Parameter                | Value                                                                        |
| ------------------------ | ---------------------------------------------------------------------------- |
| **Host Machine**         | AMD Ryzen 5 4600H (6C / 12T), 15 GiB RAM + 8 GiB swapfile                    |
| **Host OS**              | Debian Linux (Trixie)                                                        |
| **Build Container**      | `crops/poky:ubuntu-22.04`                                                    |
| **Yocto Release Branch** | `scarthgap`                                                                  |
| **Machine / Distro**     | `MACHINE = "stm32mp2"`                                                       |

## Resource Tuning & Disk Footprint

Build parameters in [configs/local.conf](configs/local.conf) were tuned to keep compilation stable within 15 GiB of physical RAM and a constrained SSD partition:

* **Memory & Concurrency (`BB_NUMBER_THREADS = "8"`, `PARALLEL_MAKE = "-j 6"`):** Capped BitBake task concurrency and per-recipe compiler jobs below the 12-thread hardware maximum, paired with an 8 GiB host swapfile, to prevent OOM kills during high-memory C++/LLVM and linker phases (`rust-llvm-native`, `boost`, `gdb`).
* **Disk Management (`INHERIT += "rm_work"`, `RM_OLD_IMAGE = "1"`):** Automatically purged intermediate recipe build trees after each task completed while preserving `downloads/` and `sstate-cache/`. This kept two complete OpenSTLinux builds under **45 GiB** total.
* **Build Telemetry (`INHERIT += "buildstats"`, `INHERIT += "buildhistory"`):** Enabled per-task timing logs and package/image metadata tracking.

### Workspace Disk Breakdown

Full output in [disk-usage.txt](disk-usage.txt):

| Directory | Size |
|---|---|
| Total Workspace (`stm32mp2-yocto/`) | `44 GiB` |
| Source Tarballs (`downloads/`) | `11 GiB` |
| Shared State Cache (`sstate-cache/`) | `5.0 GiB` |
| Deployed Images (`tmp-glibc/deploy/images/stm32mp2/`) | `3.7 GiB` |

## Build Bottlenecks (`buildstats`)

Per-task elapsed times were parsed from `tmp-glibc/buildstats/` across both builds.

### `st-image-core` (Clean Build)
 [st-image-core/buildstats.txt](st-image-core/buildstats.txt)

| Task | Elapsed Time | Bottleneck Type |
|---|---|---|
| `rust-llvm-native-1.75.0-r0:do_compile` | `51.77 min` (`3106.24 s`) | CPU / RAM (LLVM toolchain) |
| `tf-m-stm32mp-v2.1.4-stm32mp-r2.1-r0:do_fetch` | `47.59 min` (`2855.28 s`) | Network / Upstream fetch |
| `optee-os-stm32mp-4.0.0-stm32mp-r3.1-r0:do_compile` | `31.18 min` (`1870.88 s`) | CPU (Trusted OS) |
| `linux-stm32mp-6.6.129-stm32mp-r3.1-r0:do_compile` | `23.16 min` (`1389.84 s`) | CPU (Kernel image) |
| `tf-a-stm32mp-v2.10.24-stm32mp-r3.1-r0:do_compile` | `22.00 min` (`1320.21 s`) | CPU (TF-A bootloader) |
| `linux-stm32mp-6.6.129-stm32mp-r3.1-r0:do_compile_kernelmodules` | `21.43 min` (`1285.58 s`) | CPU (Kernel modules) |

### `st-image-weston` (Incremental Build over previous build cache)
 [st-image-weston/buildstats.txt](st-image-weston/buildstats.txt)

| Task | Elapsed Time | Bottleneck Type |
|---|---|---|
| `libopencsd-1.4.0-r0:do_fetch` | `14.74 min` (`884.14 s`) | Network / Upstream fetch |
| `boost-1.84.0-r0:do_compile` | `11.80 min` (`707.89 s`) | CPU / RAM (C++ templates) |
| `boost-1.84.0-r0:do_install` | `8.80 min` (`528.28 s`) | Disk I/O (headers/libs) |
| `gdb-14.2-r0:do_compile` | `7.15 min` (`428.79 s`) | CPU |
| `librsvg-native-2.57.1-r0:do_compile` | `5.81 min` (`348.84 s`) | CPU (Rust/graphics) |
| `st-image-weston-1.0-r0:do_rootfs` | `5.79 min` (`347.42 s`) | Disk I/O (`.deb` rootfs assembly) |

**Key Takeaway:** Because `st-image-weston` reused the `5.0 GiB` `sstate-cache` populated during `st-image-core`, zero time was spent recompiling `rust-llvm-native`, `linux-stm32mp`, `optee-os-stm32mp`, or `tf-a-stm32mp`. Total wall-clock time dropped by **73.6%** (`189 min` down to `49.9 min`), leaving only Weston's additional userspace libraries, graphics tooling, and rootfs assembly.

## Issues Encountered & Resolutions

* **Docker Bind-Mount Permissions:** Host workspace files mapped into `crops/poky:ubuntu-22.04` required matching UID/GID ownership so the non-root `pokyuser` inside the container could write to `build-openstlinuxweston-stm32mp2/` without permission errors. Aligned container user mapping with the host user before initializing the build directory.
* **Upstream Fetch failed (`developer.arm.com` / large git mirrors):** Slow upstream mirrors caused a fetch stall during the first `st-image-core` run (`20261221161207`, `7534.56 s`). Resuming BitBake (`20261221181757`, `3805.57 s`) picked up cleanly from completed tasks without invalidating already-built recipes.
* **Build Environment Initialization:** Bypassed interactive quirks in ST's `envsetup.sh` by sourcing `oe-init-build-env` directly with `MACHINE=stm32mp2` and `DISTRO=openstlinux-weston` configured in [configs/local.conf](configs/local.conf).

## Repository Structure & Artifacts

Binary `.ext4` images and archives are excluded via `.gitignore`. All proof files are plain text:

* [configs/](configs/) — Active `local.conf` and `bblayers.conf` used for both builds.
* [st-image-core/](st-image-core/) — `deploy-artifacts.txt`, `flashlayout.txt` (OP-TEE `.tsv` layouts),  and `buildstats.txt`.
* [st-image-weston/](st-image-weston/) — `deploy-artifacts.txt`, `flashlayout.txt` (OP-TEE `.tsv` layouts), and `buildstats.txt`.
* [disk-usage.txt](disk-usage.txt) — Workspace, `downloads/`, `sstate-cache/`, and `deploy/images/` footprint.

To verify local `.ext4` deploy artifacts against the recorded hashes:

```bash
cd /path/to/tmp-glibc/deploy/images/stm32mp2
sha256sum -c /path/to/stm32mp2-yocto-scarthgap/st-image-core/checksums.sha256
sha256sum -c /path/to/stm32mp2-yocto-scarthgap/st-image-weston/checksums.sha256
```
