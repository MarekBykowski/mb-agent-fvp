---
name: machine-options
description: Show and explain the fvp-base machine settings - what meta-arm sets, what the user's layer and local.conf change, and the FVP run parameters
when_to_use: The user asks about MACHINE fvp-base settings, FVP parameters or how to change one - e.g. "what does fvp-base.conf set", "how do I change the FVP parameters", "where is UBOOT_MACHINE set", "how do I enable SVE on the FVP", "what is FVP_CONFIG".
category: Image & Machine Configuration
argument-hint: "[variable or FVP parameter; default: overview]"
allowed-tools: [Bash, Read, Grep, Glob]
---

# Machine options

Arguments: $ARGUMENTS

Show what configures the `fvp-base` machine and the FVP model, where each value is set, and the
value in effect. The user is learning: say what a setting does and where to change it the right
way (in `meta-arm-marek` or `local.conf`, not in meta-arm).

Read-only: do not edit or run bitbake. (`bitbake -e` only if the user asks: it takes time.)

## 1. Where settings come from (paths under `~/fvp/yocto-new/`)

| Source | File |
|---|---|
| machine | `layers/meta-arm/meta-arm-bsp/conf/machine/fvp-base.conf` (and its `require`d `.inc`) |
| build | `build/conf/local.conf` (`MACHINE`, `PREFERRED_VERSION_*`, ...) |
| the user's layer | `layers/meta-arm-marek/` (`conf/layer.conf`, recipes; `grep -rn VARIABLE`) |
| run settings, generated | `build/tmp/deploy/images/fvp-base/core-image-marek-fvp-base.fvpconf` (JSON that `runfvp` reads) |
| run, by hand | `layers/meta-arm-marek/scripts/run.sh` (adds `--parameter` and `--iris-*`) |
| runfvp docs | `layers/meta-arm/documentation/runfvp.md` |

## 2. Groups to explain

- **Build**: `UBOOT_MACHINE` (U-Boot defconfig), `KERNEL_DEVICETREE`, `KERNEL_IMAGETYPE`,
  `EXTRA_IMAGEDEPENDS` (TF-A), `IMAGE_FSTYPES`/`WKS_FILE` (the `.wic`), `EFI_PROVIDER` (GRUB),
  `SERIAL_CONSOLES`, `MACHINE_FEATURES`.
- **Run (runfvp)**: `FVP_EXE`, `FVP_PROVIDER`, `FVP_CONFIG[param]` (model parameters, e.g.
  `bp.secureflashloader.fname` = BL1, `bp.flashloader0.fname` = FIP,
  `bp.virtioblockdevice.image_path` = `.wic`, `bp.virtio_net.hostbridge.userNetPorts` = ssh port
  2222), `FVP_EXTRA_ARGS` (Arm v8.x/SVE flags), `FVP_TERMINALS`, `FVP_CONSOLES`.
- **Test**: `TEST_TARGET`, `TEST_FVP_DEVICES`.

## 3. A variable or parameter in the arguments

1. Find every place it is set: `grep -rn NAME` in the sources of step 1.
2. The order that wins: `local.conf` and the user's layer over meta-arm; `?=` is a default that
   any `=` replaces; `FVP_CONFIG[...]` in `local.conf` changes one model parameter.
3. The value in effect: from the generated `.fvpconf` for run settings; for build variables from
   the files (or `bitbake -e RECIPE | grep ^NAME=` if the user runs it).
4. A model parameter's meaning: the FVP's own list, `FVP_Base_RevC-2xAEMvA --list-params`
   (in `~/fvp/Downloads/FVP_Base_RevC-2xAEMvA_11.29_27_Linux64/Base_RevC_AEMvA_pkg/models/Linux64_GCC-9.3/`;
   the user runs it, or read its output if saved).

## 4. Answer

1. **Setting**: name, value in effect, `file:line` where it is set (and what it overrides).
2. **What it does**: one or two sentences.
3. **To change it**: the line for `local.conf` or `meta-arm-marek`, and what to rebuild or
   rerun (a run setting needs only a new `.fvpconf`: `bitbake core-image-marek`; a model
   parameter for one run: the `runfvp` command from `run.sh` plus `--parameter NAME=VALUE` after
   `--`; `run.sh` itself takes only `armds`, no other arguments).
