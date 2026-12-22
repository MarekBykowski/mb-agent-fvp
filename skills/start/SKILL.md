---
name: start
description: How to build and run the FVP, and which step is next now
when_to_use: The user asks how to start, build or run - e.g. "how do I run it", "how do I build it", "how do I start the FVP", "where do I begin", "start".
category: Navigation
argument-hint: "(none)"
allowed-tools: [Bash, Read, Grep, Glob]
---

# Start

Arguments: $ARGUMENTS

Show the user how to build and run the FVP, and which step comes next.

Read-only: do not build, run, start the FVP or edit anything. The user types the commands.

## 1. The commands

Read `~/fvp/yocto-new/source_me.sh`: the functions `mb_yocto_build` and `mb_fvp_run` hold the
commands. Show them as they are there; the script is right when it differs from
`.claude/rules/fvp/fvp.md`. If the script is missing, take them from `fvp.md`
("Build and run").

## 2. The state now

Check, without changing anything:

| Check | How | Means |
|---|---|---|
| image built | `ls -l ~/fvp/yocto-new/build/tmp/deploy/images/fvp-base/` (`bl1-fvp.bin`, `fip-fvp.bin`, `Image`, `*.wic`) and their dates | no files: build first |
| bitbake running | `pgrep -af bitbake` | a build is going on: wait |
| FVP running | `pgrep -af FVP_Base` | already running: see the boot log |
| boot log | `tail -n 40 /tmp/fvp-uart0.log` | the last boot step it reached (table "Boot chain" in `fvp.md`) |

## 3. Answer

1. **Commands**: build and run, in a `sh` block, each with a short comment what it does
   (`source ... oe-init-build-env` sets up the build environment, `bitbake` builds the image,
   `run.sh` starts the FVP, `run.sh armds` also starts the Iris server for Arm DS on port 7101).
2. **State**: one line per check from step 2.
3. **Next step**: one command the user runs now, and what they should see
   (e.g. the next log line from the boot chain).

Short: the user wants to start, not to read. For more on a topic point to `/explain`.
