# Learning path: BitBake on this project

Read by `/teach bitbake` and `/recap bitbake`. Progress: `~/fvp/repos/mb-agent-fvp/progress/bitbake.md`.

Every step is done on `~/fvp/yocto-new` (Yocto whinlatter, no poky), on the user's U-Boot, TF-A
and kernel. Commands run after
`cd ~/fvp/yocto-new && source layers/openembedded-core/oe-init-build-env build`; the user runs them.

The user's own notes (read-only, older projects: meta-cxl, corstone, nanbield):
`NOTES=~/fvp/repos/meta-cxl.wiki`. Each step names the note it builds on. When a note is out of
date, say what changed and why, and propose the corrected line; the user edits the wiki. Known:
- `SRC_URI_append` is the old syntax: since Yocto 3.4 (honister) it is `SRC_URI:append`, and
  whinlatter rejects the old one.
- The notes assume a `poky/` checkout; `yocto-new` has separate `layers/`.
- Paths and aliases (`/home/bykowmar/...`) are from other machines.

Manuals in the tree: `layers/bitbake/doc/bitbake-user-manual/` (metadata syntax:
`bitbake-user-manual-metadata.rst`, fetching: `bitbake-user-manual-fetching.rst`).

## 1. Layers and recipes

- Goal: which layers make the build, how recipes are found, which `.bbappend` applies.
- Where: `build/conf/bblayers.conf`; `layers/meta-arm-marek/conf/layer.conf`
  (`BBFILE_PRIORITY_meta-arm-marek = "6"`).
- Exercise: `bitbake-layers show-layers`; `bitbake-layers show-recipes "*u-boot*"`;
  `bitbake-layers show-appends | grep -A3 -E "u-boot|trusted-firmware-a"`.
- Check: why does U-Boot 2026.07-rc2 get meta-arm's `u-boot_%.bbappend` too?
- Notes: `$NOTES/bitbake-howto.md` (show recipes, find recipe files).

## 2. Tasks

- Goal: what a recipe build is made of: fetch, unpack, patch, configure, compile, install, deploy.
- Where: `bitbake u-boot -c listtasks`; `build/tmp/work/fvp_base-poky-linux/u-boot/2026.07-rc2/temp/`
  (`log.do_*`, `run.do_*`, `log.task_order`).
- Exercise: `bitbake u-boot -c listtasks`; read `temp/log.task_order` of the last build.
- Check: which task puts `u-boot.bin` into `deploy/images/fvp-base/`?
- Notes: `$NOTES/bitbake-howto.md` (listtasks, fetch and unpack).

## 3. Variables and where they come from

- Goal: the value in effect and the history of how it got there.
- Where: `bitbake -e u-boot`; `bitbake-getvar -r u-boot SRC_URI` (shows every assignment, file and
  line).
- Exercise: `bitbake-getvar -r u-boot SRC_URI` and `bitbake-getvar -r trusted-firmware-a
  SRC_URI_TRUSTED_FIRMWARE_A`; find the line of the user's layer in the history.
- Check: why does the TF-A bbappend set `SRC_URI_TRUSTED_FIRMWARE_A` and not `SRC_URI`?
- Notes: `$NOTES/bitbake-howto.md` (`bitbake -e`, `WORKDIR`).

## 4. Syntax: assignments, append, remove, overrides

- Goal: `=`, `?=`, `??=`, `:=`, `+=`, `.=`, `:append`, `:prepend`, `:remove`, overrides like
  `:fvp-base`, and the order they apply in.
- Where: `layers/meta-arm-marek/recipes-kernel/linux/linux-yocto_4.19.bb`
  (`KBRANCH ?=`, `SRC_URI:remove:fvp-base`); `layers/meta-arm/meta-arm-bsp/recipes-bsp/u-boot/u-boot-fvp-base.inc`
  (`SRC_URI:append`); `build/conf/local.conf` (`MACHINE ??=`).
- Exercise: `bitbake-getvar -r linux-yocto SRC_URI` and find what `:remove:fvp-base` removed.
- Check: `:append` vs `+=`: which adds a space, and which is applied last?
- Notes: `$NOTES/bitbake-howto.md` (`bitbake_append`: old `_append` syntax; correct it).

## 5. .bb and .bbappend, FILESEXTRAPATHS

- Goal: how an append changes a recipe from another layer, and how `file://` files are found.
- Where: `layers/meta-arm-marek/recipes-bsp/trusted-firmware-a/trusted-firmware-a_%.bbappend`
  (`FILESEXTRAPATHS:prepend`); `u-boot_2026.07-rc2.bb` (`FILESEXTRAPATHS:prepend :=
  "${THISDIR}/${PV}:"`, `config-*.cfg` in `2026.07-rc2/`).
- Exercise: `bitbake-getvar -r u-boot FILESPATH`; find where `config-logging.cfg` is taken from.
- Check: why `:=` and not `=` for `FILESEXTRAPATHS`?

## 6. Fetching from git: SRCREV, AUTOREV, downloads

- Goal: how bitbake fetches the forks, and why a local commit is not built until pushed.
- Where: `SRC_URI` lines of the three recipes (`.claude/rules/fvp/fvp.md`, "The user's layer");
  `build/downloads/git2/github.com.MarekBykowski.u-boot.git` (bare mirror).
- Exercise: `git -C build/downloads/git2/github.com.MarekBykowski.u-boot.git log -1
  branch-v2026.07-rc2`; compare with the built commit (`/bsp-sources`).
- Check: what does `AUTOREV` cost on every parse, and what would a fixed `SRCREV` change?

## 7. Work dir, logs, run files

- Goal: where a recipe is built and how to read a failed task.
- Where: `build/tmp/work/fvp_base-poky-linux/u-boot/2026.07-rc2/` (`sources/`, `build/`, `temp/`,
  `deploy-u-boot/`); `build/tmp/log/cooker/fvp-base/console-latest.log`.
- Exercise: open `temp/run.do_compile` and find the `make` line that builds U-Boot.
- Check: what is the difference between `log.do_compile` and `run.do_compile`?
- Notes: `$NOTES/bitbake-howto.md` (`WORKDIR`).

## 8. sstate and rebuilding

- Goal: when bitbake rebuilds, and the clean commands: `-c clean`, `-c cleansstate`, `-c cleanall`,
  `-C TASK`, `-f`.
- Where: `build/sstate-cache/`; stamps in `build/tmp/stamps/`.
- Exercise: change nothing and run `bitbake u-boot` twice; then `bitbake -C do_configure u-boot`;
  compare what ran (`log.task_order`).
- Check: after a push to the fork, which command makes bitbake fetch the new commit?
- Notes: `$NOTES/bitbake-howto.md` (`bitbake_uboot`: `-c clean`, `-C do_configure`).

## 9. Kconfig in Yocto: menuconfig, diffconfig, fragments

- Goal: change U-Boot or kernel config the Yocto way: a `.cfg` fragment in the layer.
- Where: `config-*.cfg` for U-Boot in `meta-arm-marek`; `labs-debug.cfg` for the kernel;
  `layers/openembedded-core/meta/classes-recipe/cml1.bbclass` (`do_menuconfig`, `do_diffconfig`).
- Exercise: `bitbake u-boot -c menuconfig`, change one option, `bitbake u-boot -c diffconfig`, read
  the fragment it writes.
- Check: why a fragment and not a full defconfig in the layer?
- Notes: `$NOTES/kernel-.config-in-Yocto.md` (`kernel_configme`, `diffconfig`).

## 10. devshell and devtool

- Goal: work inside a recipe's build environment; `devtool modify` for a quick change.
- Where: `bitbake -c devshell u-boot`; `layers/openembedded-core/scripts/devtool`.
- Exercise: `bitbake -c devshell u-boot`, run `make` there, exit.
- Check: with forks on GitHub, when is `devtool modify` useful and when is the fork better?
- Notes: `$NOTES/bitbake-howto.md` (devshell), `$NOTES/devtool.md`.

## 11. Dependencies and the image

- Goal: what goes into `core-image-marek` and why.
- Where: `layers/meta-arm-marek/recipes-core/images/core-image-marek.bb`
  (`require core-image-minimal.bb`, `IMAGE_INSTALL += "mb-labs kernel-modules"`).
- Exercise: `bitbake -g core-image-marek`; read `pn-buildlist`; `bitbake-getvar -r
  core-image-marek IMAGE_INSTALL`.
- Check: how does TF-A get into the build when no image installs it (`EXTRA_IMAGEDEPENDS`)?
- Notes: `$NOTES/bitbake-howto.md` (yocto images, `bitbake -g`).

## 12. WIC and deploy

- Goal: how the `.wic` disk image is made and what is in it.
- Where: `fvp-base.conf` (`IMAGE_FSTYPES += "wic"`, `WKS_FILE ?= "efi-disk.wks.in"`);
  `layers/meta-arm/meta-arm/wic/efi-disk.wks.in`; `deploy/images/fvp-base/core-image-marek-fvp-base.wic`.
- Exercise: `wic ls deploy/images/fvp-base/core-image-marek-fvp-base.wic` and the EFI partition.
- Check: where does GRUB's `grub.cfg` in the image come from?
- Notes: `$NOTES/WIC.md`.

## 13. SDK and gdb (optional)

- Goal: an SDK for `core-image-marek`, and remote debugging with gdbserver.
- Where: `bitbake core-image-marek -c populate_sdk`.
- Exercise: build the SDK, cross-compile one of the lab programs, run it over ssh (port 2222).
- Check: what is in the SDK that the image does not have?
- Notes: `$NOTES/SDK.md`, `$NOTES/eSDK.md`, `$NOTES/gdb-and-gdbserver-from-Yocto.md`.
