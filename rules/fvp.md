# Arm FVP Base with Yocto and meta-arm

A learning project: a BSP for the Armv8-A Base Platform FVP (`fvp-base`), built with Yocto and
meta-arm, booting TF-A -> U-Boot -> Linux. Focus: how meta-arm supports `fvp-base` (machine
config, bbappends, `.inc` files, patches) and what of it could go upstream.

## Build and run (the user runs these)

The commands live in `~/fvp/yocto-new/source_me.sh`: `source source_me.sh`, then `mb_yocto_build`
and `mb_fvp_run` print them. When the script and this file differ, the script is right.

```sh
cd ~/fvp/yocto-new
source layers/openembedded-core/oe-init-build-env build
bitbake core-image-marek

cd ~/fvp/yocto-new
./layers/meta-arm-marek/scripts/run.sh          # normal FVP boot
./layers/meta-arm-marek/scripts/run.sh armds    # with the Iris server (Arm DS debug, port 7101)
```

- `run.sh` needs DISPLAY (VNC desktop, or `DISPLAY=:1`).
- UART0 (console) opens in a tmux window; a copy goes to `/tmp/fvp-uart0.log` (buffered, lags).
- U-Boot may stop at its prompt: `boot` or `run bootcmd`.
- Booted Linux: `ssh -p 2222 root@localhost`, no password.
- Built images: `build/tmp/deploy/images/fvp-base/` (`bl1-fvp.bin`, `fip-fvp.bin`, `Image`, `core-image-marek-fvp-base.wic`).

## Where things are (in the `fvp` container)

```
~/fvp/yocto-new/                   the project: Yocto without poky
  layers/bitbake, openembedded-core, meta-yocto
  layers/meta-arm/                 fork, branch fvp-whinlatter
  layers/meta-arm-marek/           the user's layer, branch fvp-whinlatter
  build/conf/local.conf            MACHINE=fvp-base, PREFERRED_VERSION_u-boot, linux-yocto
  build/tmp/                       work dirs, deploy/images/fvp-base/, logs
  layers/meta-arm-marek/scripts/run.sh   starts the FVP (runfvp)
~/fvp/repos/u-boot/                fork of U-Boot (remote github; origin = upstream)
~/fvp/repos/trusted-firmware-a/    fork of TF-A (remote github; origin = upstream)
~/fvp/Downloads/FVP_Base_RevC-2xAEMvA_11.29_27_Linux64/   the FVP model
```

## Boot chain and its log lines

From a real boot (`/tmp/fvp-uart0.log`, 2026-12-22):

```
BL1 (TF-A, ROM) -> BL2 (TF-A, S-EL1) -> back to BL1 -> BL31 (TF-A, EL3 runtime)
  -> BL33 = U-Boot -> bootefi -> GRUB -> EFI stub -> Linux -> login:
```

| Step | Log line | Printed by |
|---|---|---|
| BL1 | `BL1: v2.13.0(...)` | TF-A version banner |
| BL1 -> BL2 | `BL1: Booting BL2` | `trusted-firmware-a/bl1/bl1_main.c` |
| BL2 | `BL2: v2.13.0(...)` | TF-A version banner |
| BL2 -> BL31 | `BL1: Booting BL31` | `bl1/bl1_main.c` `bl1_print_next_bl_ep_info()`: BL2 runs at S-EL1 and asks BL1 by SMC to start BL31. `BL2: Booting BL31` (`bl2/bl2_main.c`) appears only with `BL2_RUNS_AT_EL3` |
| BL31 | `BL31: v2.13.0(...)` | TF-A version banner; `BL31: Preparing for EL3 exit` is INFO: debug builds only |
| U-Boot | `U-Boot 2026.07-rc2 (...) arm_fvp` | U-Boot banner (the user's fork prints `mb:` debug lines too) |
| U-Boot waits | `Hit any key to stop autoboot:` | `u-boot/common/autoboot.c`; a key gives the `=>` prompt: `boot` continues |
| U-Boot -> EFI | `Scanning virtio :1...`, `Booting: Label: virtio 0` | distro boot, `bootefi` loads `EFI/BOOT/bootaa64.efi` from the `.wic` |
| GRUB | `GNU GRUB  version 2.12` | grub-efi (`EFI_PROVIDER` in `fvp-base.conf`) |
| Linux | `EFI stub: Booting Linux Kernel...`, `Booting Linux on physical CPU 0x0` | kernel EFI stub; `arch/arm64/kernel/setup.c` |
| done | `fvp-base login:` | getty |

`Starting kernel ...` (`u-boot/arch/arm/lib/bootm.c`) does not appear: U-Boot starts Linux through
EFI and GRUB, not `booti`.

## How meta-arm supports fvp-base

| What | Where (under `layers/meta-arm/`) |
|---|---|
| machine | `meta-arm-bsp/conf/machine/fvp-base.conf` (`UBOOT_MACHINE = vexpress_fvp_defconfig`, TF-A in `EXTRA_IMAGEDEPENDS`) |
| TF-A | `meta-arm-bsp/recipes-bsp/trusted-firmware-a/trusted-firmware-a_%.bbappend` -> `trusted-firmware-a-fvp-base.inc` (`TFA_PLATFORM=fvp`, `bl1 bl2 bl31 dtbs fip`, GICv3, optional OP-TEE SPMC, measured boot) |
| U-Boot | `meta-arm-bsp/recipes-bsp/u-boot/u-boot_%.bbappend` -> `u-boot-fvp-base.inc` (`virtio-boot.cfg`, patches in `u-boot/fvp-base/`) |
| kernel | `meta-arm-bsp/recipes-kernel/linux/linux-arm-platforms.inc` (`fvp-base/0001-arm64-dts-fvp-Enable-virtio-rng-support.patch`) |
| others | bbappends for edk2, optee-os, optee-test, trusted-services, boot-wrapper-aarch64 |
| runfvp | `scripts/runfvp`, docs `documentation/runfvp.md`; machine docs `meta-arm-bsp/documentation/fvp-base.md` |

TF-A recipes in meta-arm: `meta-arm/recipes-bsp/trusted-firmware-a/` (2.10.x LTS, 2.12.x, 2.13.0, git).

## The user's layer (`layers/meta-arm-marek/`)

The user develops on branches in their forks, not with patches in Yocto, and it stays so. The
layer only points the recipes at the forks.

The layers (paths under `~/fvp/yocto-new/layers/`):

| Layer | Repo | Branch |
|---|---|---|
| `meta-arm-marek/` | `github.com/MarekBykowski/meta-arm-marek` (remote `origin`) | `fvp-whinlatter` |
| `meta-arm/` | `github.com/MarekBykowski/meta-arm` (remote `github`; `origin` = yoctoproject) | `fvp-whinlatter` |

Where each component's source is set (file:line, under `~/fvp/yocto-new/layers/`):

| Component | Recipe or append | Lines | Source repo, branch | Local clone (branch now) |
|---|---|---|---|---|
| U-Boot | `meta-arm-marek/recipes-bsp/u-boot/u-boot_2026.07-rc2.bb` (new recipe, not an append) | `SRC_URI` :11, `SRCREV` :12; `config-*.cfg` from `2026.07-rc2/` | `github.com/MarekBykowski/u-boot`, `branch-v2026.07-rc2`, `AUTOREV` | `~/fvp/repos/u-boot` (`fvp-base`) |
| TF-A | `meta-arm-marek/recipes-bsp/trusted-firmware-a/trusted-firmware-a_%.bbappend` (append to meta-arm's 2.13.0 recipe) | `SRC_URI_TRUSTED_FIRMWARE_A` :6, `SRCREV_tfa` :7, `SRCBRANCH` :8 | `github.com/MarekBykowski/trusted-firmware-a`, `master`, `AUTOREV` | `~/fvp/repos/trusted-firmware-a` (`lts-v2.10`) |
| kernel | `meta-arm-marek/recipes-kernel/linux/linux-yocto_4.19.bb` (new recipe) | `KBRANCH` :1, `SRC_URI` :6, `SRCREV_machine` :8 | `github.com/MarekBykowski/linux_kernel_4_19`, `marek_learning`, `AUTOREV` | none |

What meta-arm adds on top (under `~/fvp/yocto-new/layers/meta-arm/`):

| Component | File | Adds |
|---|---|---|
| U-Boot | `meta-arm-bsp/recipes-bsp/u-boot/u-boot_%.bbappend` -> `u-boot-fvp-base.inc` | `virtio-boot.cfg`, `0001-vexpress64-fvp-base-kconfig-fixes-for-master.patch` |
| TF-A | `meta-arm/recipes-bsp/trusted-firmware-a/trusted-firmware-a_2.13.0.bb` :18-19 | `0001-fix-arm-re-enable-console-by-default-in-BL31.patch`, `0002-fix-css-don-t-require-the-GICC-frame-to-be-defined-o.patch` |
| TF-A | `meta-arm-bsp/recipes-bsp/trusted-firmware-a/trusted-firmware-a_%.bbappend` -> `trusted-firmware-a-fvp-base.inc` | `TFA_PLATFORM=fvp`, build targets, GICv3 |
| machine | `meta-arm-bsp/conf/machine/fvp-base.conf` | `UBOOT_MACHINE`, `KERNEL_DEVICETREE`, `FVP_*` run settings |

`AUTOREV` is on purpose. `~/fvp/yocto-new/build/conf/local.conf` picks the versions:
`PREFERRED_VERSION_u-boot = "2026.07-rc2"`, `PREFERRED_VERSION_linux-yocto = "4.19%"`. Patch files
in the layer that no `SRC_URI` lists are unused. The layer also has
`recipes-core/images/core-image-marek.bb` and lab recipes (`recipes-devtools/*-lab`).

### Where bitbake takes the sources from

```
 local clones (edit here)                GitHub (the forks)                  bitbake (build)
 ─────────────────────────               ──────────────────                  ───────────────
 ~/fvp/repos/u-boot                      MarekBykowski/u-boot
   branch fvp-base    ── git push ──▶      branch-v2026.07-rc2  ──fetch──▶   u-boot 2026.07-rc2
                                                                  AUTOREV    (newest commit
 ~/fvp/repos/trusted-firmware-a          MarekBykowski/                       on the branch)
   branch lts-v2.10   ── git push ──▶      trusted-firmware-a
                                           branch master        ──fetch──▶   trusted-firmware-a
                                                                  AUTOREV    2.13.0
 (no local clone)                        MarekBykowski/
                                           linux_kernel_4_19
                                           branch marek_learning ──fetch──▶  linux-yocto 4.19
                                                                  AUTOREV
```

A commit reaches the build only when it is pushed to the branch the recipe names. The local
branch names differ from them today: push with `git push github LOCAL:REMOTE` or switch branches.

### Who sets what (layers, top wins)

Paths under `~/fvp/yocto-new/layers/`.

```
 meta-arm-marek/   (github MarekBykowski/meta-arm-marek, branch fvp-whinlatter)
 ├─ recipes-bsp/u-boot/u-boot_2026.07-rc2.bb ............ :11 SRC_URI = fork u-boot
 │                                                          branch-v2026.07-rc2, AUTOREV
 │    └─ 2026.07-rc2/config-{logging,bootdelay,meminfo}.cfg
 ├─ recipes-bsp/trusted-firmware-a/trusted-firmware-a_%.bbappend
 │                                                      ... :6 fork trusted-firmware-a
 │                                                          :8 SRCBRANCH = master, AUTOREV
 └─ recipes-kernel/linux/linux-yocto_4.19.bb ............ :1 KBRANCH = marek_learning
                                                         :6 fork linux_kernel_4_19, AUTOREV
                         │
                         ▼ still applied on top of the forks
 meta-arm/         (github MarekBykowski/meta-arm, branch fvp-whinlatter)
 ├─ meta-arm-bsp/recipes-bsp/u-boot/u-boot_%.bbappend ─▶ u-boot-fvp-base.inc
 │    + virtio-boot.cfg
 │    + u-boot/fvp-base/0001-vexpress64-fvp-base-kconfig-fixes-for-master.patch  ◀ patch
 ├─ meta-arm/recipes-bsp/trusted-firmware-a/trusted-firmware-a_2.13.0.bb (the recipe)
 │    :18 + 0001-fix-arm-re-enable-console-by-default-in-BL31.patch              ◀ patch
 │    :19 + 0002-fix-css-don-t-require-the-GICC-frame-to-be-defined-o.patch     ◀ patch
 ├─ meta-arm-bsp/recipes-bsp/trusted-firmware-a/trusted-firmware-a_%.bbappend
 │    ─▶ trusted-firmware-a-fvp-base.inc (TFA_PLATFORM=fvp, targets, GICv3)
 └─ meta-arm-bsp/conf/machine/fvp-base.conf (UBOOT_MACHINE, FVP_* run settings)
                         │
                         ▼
 openembedded-core/meta/recipes-bsp/u-boot/u-boot.inc, recipes-kernel/linux/linux-yocto.inc
```

meta-arm's `u-boot_%.bbappend` matches every U-Boot version, the user's new recipe too; the TF-A
patches come with meta-arm's 2.13.0 recipe. So the build is the fork plus meta-arm's patches.
When a fork already has the change a patch makes, `do_patch` fails: check
`build/tmp/work/fvp_base-poky-linux/<recipe>/<version>/temp/log.do_patch` ("Applying patch").

### The daily cycle

```
 edit ─▶ commit ─▶ git push github <branch from SRC_URI> ─▶ bitbake core-image-marek ─▶ run.sh
  (~/fvp/repos/...)                                          (AUTOREV fetches the new
                                                             commit; bitbake -c cleansstate
                                                             RECIPE if it does not)
```

## Finding what is in effect

```sh
cd ~/fvp/yocto-new && source layers/openembedded-core/oe-init-build-env build
bitbake-layers show-appends | grep -A3 -E "u-boot|trusted-firmware-a"
bitbake -e u-boot | grep -E "^(PV|SRC_URI|SRCREV|UBOOT_MACHINE)="
bitbake -e trusted-firmware-a | grep -E "^(PV|SRC_URI|TFA_PLATFORM|TFA_BUILD_TARGET|EXTRA_OEMAKE)="
bitbake -e virtual/kernel | grep -E "^(PV|SRC_URI|SRCREV_machine|KBRANCH)="
```

Work dirs and logs: `build/tmp/work/<arch>/<recipe>/<version>/` (`temp/log.do_*`, the unpacked source).

## Docs in the source trees

- TF-A: `~/fvp/repos/trusted-firmware-a/docs/` (FVP: `docs/plat/arm/fvp/index.rst`)
- U-Boot: `~/fvp/repos/u-boot/doc/board/armltd/vexpress64.rst`
- Ideas for U-Boot upstream patches: `~/fvp/yocto-new/vexpress64-upstream-proposals.md`
- The user's notes on sending patches: `~/fvp/yocto-new/layers/meta-arm-marek/mailing-list.md`
