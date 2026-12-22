---
name: boot-log
description: Read the FVP boot log, find where the boot stopped and which code printed the last line
when_to_use: The user asks how far the FVP booted, why it hangs or what a boot log line means - e.g. "where did it stop", "it hangs after U-Boot", "check the boot log", "what is this line in the UART".
category: Build & Boot Debugging
argument-hint: "[log file or a log line; default: /tmp/fvp-uart0.log]"
allowed-tools: [Bash, Read, Grep, Glob]
---

# Boot log

Arguments: $ARGUMENTS

Read the UART log of the FVP, map it on the boot chain, and say where it stopped and why. The
user is learning the boot flow: name the stage, the component and the code behind the line.

Read-only: do not start or stop the FVP, do not type into the console, do not edit.

## 1. Know the boot chain

Use `.claude/rules/fvp/fvp.md` (already in context), "Boot chain and its log lines": the steps in order,
the line each prints, and the source file.

## 2. Read the log

- Default `/tmp/fvp-uart0.log` (UART0; FVP writes it buffered, so the end may lag a few seconds).
- `pgrep -af FVP_Base`: running or stopped.
- Find each step's line in order (`grep -n`); the last one found is where the boot is.
- Look for error lines: `ERROR:`, `PANIC`, `Unhandled Exception` (TF-A); `Error`, `## `,
  `Bad `, `Wrong Image Format`, `No such device` (U-Boot); `error:` (GRUB); `Kernel panic`,
  `Unable to handle`, `Oops`, `VFS: Unable to mount root` (Linux).
- A line given in the arguments: find which component prints it with `grep -rn` in the source
  (`~/fvp/repos/trusted-firmware-a`, `~/fvp/repos/u-boot`; for the kernel the work dir
  `build/tmp/work/*/linux-yocto/*/git`).

## 3. Where it stopped

| Last step seen | Component | Look at |
|---|---|---|
| nothing | FVP, BL1 | FVP running? `bl1-fvp.bin` in `FVP_CONFIG[bp.secureflashloader.fname]` |
| BL1 / BL2 lines | TF-A | `fip-fvp.bin`, TF-A errors; the user's fork (`master`) |
| `BL31` | TF-A -> U-Boot handover | BL33 in the FIP, U-Boot build |
| `U-Boot`, `=>` prompt | U-Boot | stopped at the prompt on purpose (bootdelay): `boot` |
| `Scanning virtio`, `Booting: Label` | U-Boot distro boot, EFI | `.wic` image, virtio block device |
| `GNU GRUB` | GRUB | `grub.cfg` in the `.wic` |
| `EFI stub`, `Booting Linux` | kernel | kernel messages, DTB, root device |
| after `Booting Linux`, no `login:` | kernel, rootfs, init | panic, root mount, systemd/getty |

## 4. Answer

1. **Reached**: the last boot step, with the log line and its line number.
2. **Stopped because**: the error line if any, quoted; or "still running / waiting at a prompt".
3. **Code**: which component and `file:line` prints the last line (found with grep, not guessed).
4. **Next**: one thing the user does (a command at the prompt, a check, or `/diagnose` / a fork
   change); to understand a stage, `/explain` it.
