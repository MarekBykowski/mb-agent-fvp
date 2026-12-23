# mb-agent-fvp

The FVP layer for [mb-agent](https://github.com/MarekBykowski/mb-agent): Arm FVP Base built with Yocto and meta-arm.

## Install

This layer needs [mb-agent](https://github.com/MarekBykowski/mb-agent) (the base layer); see its README.
Clone mb-agent-fvp layer, then add it to the project with:

```sh
git clone https://github.com/MarekBykowski/mb-agent-fvp.git ~/fvp/repos/mb-agent-fvp
cd ~/fvp/yocto-new
mb-agent.sh add-layer ~/fvp/repos/mb-agent-fvp
```

## Update

```sh
git -C ~/fvp/repos/mb-agent-fvp pull
cd ~/fvp/yocto-new
mb-agent.sh update
```

## Files

```
LAYER.conf                 # NAME=fvp PRIORITY=10 DEPENDS=base
rules/fvp.md               # the project map, loaded in every session: build and run, sources,
                           # boot chain, the user's layer and forks, meta-arm fvp-base support
data/stages/fvp.md         # stages for /what-next: fork change, build, run, boot, target
data/review/fvp.md         # rules for /review-commit: U-Boot, TF-A, meta-arm
data/upstream/fvp.md       # for /upstream-proposals: where the local changes are
data/teach/u-boot.md       # learning path for /teach u-boot, /teach u-boot map, /recap u-boot
data/teach/bitbake.md      # learning path for /teach bitbake, built on the notes in meta-cxl.wiki
.learning/teach/*.md       # your progress, written by /teach; ignored by git, never pushed
skills/start/              # /start: how to build and run, and the next step
skills/diagnose/           # /diagnose: why a bitbake build failed
skills/boot-log/           # /boot-log: where the FVP boot stopped
skills/bsp-sources/        # /bsp-sources: recipe, fork branch, built commit, unpushed commits
skills/machine-options/    # /machine-options: fvp-base.conf, FVP_CONFIG, where to change them
```
