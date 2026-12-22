# Learning path: U-Boot on FVP Base

Read by `/teach u-boot` and `/recap u-boot`. Progress: `~/fvp/repos/mb-agent-fvp/progress/u-boot.md`.

Source as built (U-Boot 2026.07-rc2, the fork plus meta-arm's patch):
`SRC=~/fvp/yocto-new/build/tmp/work/fvp_base-poky-linux/u-boot/2026.07-rc2/sources/u-boot-2026.07-rc2`
Config as built: `~/fvp/yocto-new/build/tmp/work/fvp_base-poky-linux/u-boot/2026.07-rc2/build/.config`
The fork for changes: `~/fvp/repos/u-boot` (see `.claude/rules/fvp/fvp.md`, "The user's layer").
Boot log: `/tmp/fvp-uart0.log`.

## 1. Where U-Boot comes from here

- Goal: know which recipe, fork, branch, defconfig and fragments make this U-Boot.
- Where: `layers/meta-arm-marek/recipes-bsp/u-boot/u-boot_2026.07-rc2.bb`;
  `fvp-base.conf` `UBOOT_MACHINE = "vexpress_fvp_defconfig"`; `SRC/configs/vexpress_fvp_defconfig`;
  fragments `config-*.cfg` and meta-arm's `virtio-boot.cfg`; result in `build/.config`.
- Exercise: find `CONFIG_BOOTDELAY` and `CONFIG_BOOTCOMMAND` in `build/.config` and say which
  fragment set each.
- Check: why is `CONFIG_BOOTDELAY=15` and not the defconfig's value?

## 2. How U-Boot is started

- Goal: how BL31 (TF-A) hands over to U-Boot (BL33), and where U-Boot is in memory.
- Where: TF-A recipe `BL33=${DEPLOY_DIR_IMAGE}/u-boot.bin` (meta-arm
  `trusted-firmware-a.inc`), U-Boot inside `fip-fvp.bin`; TF-A
  `plat/arm/board/fvp/include/platform_def.h` `PLAT_ARM_NS_IMAGE_BASE` (DRAM1 base + 0x8000000);
  U-Boot `CONFIG_TEXT_BASE=0x88000000`.
- Exercise: in the boot log find the last TF-A line and the first U-Boot line; with
  `run.sh armds` set a breakpoint at 0x88000000.
- Check: what would happen if `CONFIG_TEXT_BASE` differed from `PLAT_ARM_NS_IMAGE_BASE`?

## 3. The first instructions: start.S and the device tree from TF-A

- Goal: what U-Boot does before C code; how it keeps the DTB TF-A passed in x0.
- Where: `SRC/arch/arm/cpu/armv8/start.S` (`b save_boot_params`);
  `SRC/board/armltd/vexpress64/lowlevel_init.S` (`save_boot_params` stores x0 into
  `prior_stage_fdt_address`); `CONFIG_OF_HAS_PRIOR_STAGE=y`;
  `SRC/board/armltd/vexpress64/vexpress64.c` (`is_valid_dtb`, `prior_stage_fdt_address`).
- Exercise: break at `save_boot_params` and read x0; dump the DTB at that address.
- Check: why does U-Boot check for a `memory` node before trusting the DTB?

## 4. board_init_f: before relocation

- Goal: the init sequence before DRAM is set up, and global data (`gd`).
- Where: `SRC/arch/arm/lib/crt0_64.S` (`_main`), `SRC/common/board_f.c` (`board_init_f`,
  `initcall_run_f`: the `INITCALL(...)` list); `dram_init` in `vexpress64.c`; log `DRAM:  2 GiB`
  (`board_f.c`), `Model: FVP Base` (`SRC/common/board_info.c`; the fork adds `mb:` lines there).
- Exercise: find the `INITCALL` that prints `DRAM:` and the one that prints `Model:`.
- Check: why can U-Boot not use normal global variables before relocation?

## 5. Relocation and board_init_r

- Goal: why U-Boot copies itself to the top of DRAM, and what runs after.
- Where: `SRC/common/board_f.c` (`reloc_*`, `setup_reloc`), `crt0_64.S` (`relocate_code`),
  `SRC/common/board_r.c` (`board_init_r`, `initcall_run_r`); log `Core: 29 devices, 14 uclasses`.
- Exercise: print `bdinfo` at the `=>` prompt and find `relocaddr`.
- Check: after relocation, at which address does a breakpoint on a function need to be set?

## 6. Driver model and the device tree

- Goal: devices, uclasses and drivers bound from the DTB.
- Where: `CONFIG_OF_CONTROL`, `CONFIG_OF_BOARD`, `CONFIG_DEFAULT_DEVICE_TREE="arm_fvp"`,
  `SRC/arch/arm/dts/fvp-base-revc.dts`, `arm_fvp.dts`; serial `serial@90000` in the log.
- Exercise: at `=>`: `dm tree`, `dm uclass`; find the PL011 serial and virtio devices.
- Check: where does the DTB U-Boot uses come from on this board: built in or from TF-A?

## 7. Environment and boot: bootcmd, distro boot, EFI

- Goal: from the prompt to Linux: `bootcmd`, `virtio_boot`, distro boot, `bootefi`, GRUB.
- Where: `CONFIG_BOOTCOMMAND="run virtio_boot"`; `SRC/include/config_distro_bootcmd.h`
  (`virtio_boot=`); `SRC/common/autoboot.c` (`Hit any key`); `SRC/cmd/bootefi.c`;
  `deploy/images/fvp-base/u-boot-initial-env`; log `Scanning virtio`, `GNU GRUB`.
- Exercise: stop at `=>`, `printenv bootcmd virtio_boot`, then `boot`; follow the log.
- Check: why does the log show no `Starting kernel ...`?

## 8. Configuration and logging

- Goal: Kconfig, defconfig, `.cfg` fragments, log levels.
- Where: `config-logging.cfg` (`CONFIG_LOG`, `CONFIG_LOG_DEFAULT_LEVEL=6`),
  `config-bootdelay.cfg`, `config-meminfo.cfg`; `bitbake -c menuconfig u-boot`,
  `bitbake -c diffconfig u-boot` (the user runs them).
- Exercise: at `=>`: `log level`, then `log level 7`; see what changes.
- Check: what is the difference between `CONFIG_LOG_MAX_LEVEL` and `CONFIG_LOG_DEFAULT_LEVEL`?

## 9. Debugging

- Goal: debug U-Boot on the FVP: Arm DS with Iris, symbols before and after relocation.
- Where: `run.sh armds` (Iris port 7101); `u-boot` ELF in the build dir; `relocaddr` from step 5.
- Exercise: connect Arm DS, break at `board_init_f`, then at `board_init_r` after relocation.
- Check: which symbol offset do you add to break in relocated code?

## 10. A change end to end

- Goal: the user's workflow: change in the fork, push, build, boot, see it.
- Where: `~/fvp/repos/u-boot`; push to `branch-v2026.07-rc2` (`AUTOREV`); `bitbake
  core-image-marek`; `/bsp-sources` to check the built commit.
- Exercise: add a `printf` next to the fork's `mb: before checkboard` in
  `common/board_info.c`, push, build, boot, find it in the log.
- Check: why does a local commit not reach the build until it is pushed?
