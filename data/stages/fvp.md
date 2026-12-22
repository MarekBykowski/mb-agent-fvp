# Stages: FVP Base with Yocto and meta-arm

Read by `/what-next`. Paths are in the `fvp` container. Checks are read-only. In order: the first
stage not done is where the user is. Details: `.claude/rules/fvp/fvp.md`.

## 1. Change in a fork (optional: only when working on U-Boot, TF-A or the kernel)

- Checks:
  - `git -C ~/fvp/repos/u-boot status -sb`, `git -C ~/fvp/repos/u-boot log --oneline -3`
  - same for `~/fvp/repos/trusted-firmware-a`
  - pushed? `git -C REPO log --oneline github/BRANCH..HEAD` (BRANCH: the one the recipe builds,
    see "The user's layer" in `fvp.md`)
- Done when: nothing uncommitted and the commits are on the branch the recipe builds, on GitHub.
- Next: commit; `git push github LOCAL:REMOTE` (e.g. `fvp-base:branch-v2026.07-rc2` for U-Boot).
- Why: bitbake fetches the fork from GitHub (`AUTOREV`), never the local clone.

## 2. Build

- Checks:
  - `pgrep -af bitbake` (running: wait, or see its console)
  - `ls -lt ~/fvp/yocto-new/build/tmp/deploy/images/fvp-base/ | head` (files and dates)
  - last build result: `tail -n 30 ~/fvp/yocto-new/build/tmp/log/cooker/fvp-base/console-latest.log`
    (`ERROR:` lines, "Summary: ... failed")
- Done when: `bl1-fvp.bin`, `fip-fvp.bin`, `Image`, `core-image-marek-fvp-base.wic` are newer than
  the last change in step 1, and the last build has no `ERROR:`.
- Next: `mb_yocto_build` (from `~/fvp/yocto-new/source_me.sh`): `source
  layers/openembedded-core/oe-init-build-env build`, `bitbake core-image-marek`.
- Failed: `/diagnose`.
- Why: TF-A (`bl1`, `fip`), U-Boot (inside `fip`), the kernel and the rootfs (`.wic`) all come from
  this one build.

## 3. The change is in the build (after step 1 only)

- Checks: `grep -h "Applying patch\|ERROR" build/tmp/work/fvp_base-poky-linux/u-boot/*/temp/log.do_patch`;
  the commit bitbake used: `ls build/tmp/work/fvp_base-poky-linux/u-boot/*/git` + `git -C ... log -1`
  (`/bsp-sources` shows it for all components).
- Done when: the commit bitbake built is the one pushed in step 1.
- Next: `bitbake -c cleansstate u-boot` (or the recipe), then build again.

## 4. Run the FVP

- Checks: `pgrep -af FVP_Base`; DISPLAY for the GUI (VNC desktop).
- Done when: the FVP runs and `/tmp/fvp-uart0.log` is growing.
- Next: `mb_fvp_run`: `./layers/meta-arm-marek/scripts/run.sh` (or `run.sh armds` for Arm DS).

## 5. Boot

- Checks: `tail -n 40 /tmp/fvp-uart0.log`; the last line of the boot chain table in `fvp.md`.
- Done when: `fvp-base login:`.
- Next, by the last line seen:
  - `Hit any key to stop autoboot` / `=>`: U-Boot waits; type `boot`.
  - stops before `U-Boot`: TF-A; `/boot-log`.
  - stops between `U-Boot` and `EFI stub`: U-Boot distro boot, GRUB; `/boot-log`.
  - stops after `Booting Linux`: kernel or rootfs; `/boot-log`.

## 6. On the target

- Checks: `ssh -p 2222 root@localhost true` (the user runs it; port from `fvp-base.conf`).
- Done when: login works.
- Next: what the user wants to learn; `/explain` a part of the boot, or step 1 with a change.
