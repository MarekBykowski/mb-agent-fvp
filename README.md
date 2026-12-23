# mb-agent-fvp

The FVP layer for [mb-agent](https://github.com/MarekBykowski/mb-agent): Arm FVP Base built with Yocto and meta-arm.

## Install

This layer needs [mb-agent](https://github.com/MarekBykowski/mb-agent) (the base layer; see its
README) and [mb-agent-yocto](https://github.com/MarekBykowski/mb-agent-yocto). Clone both layers,
then add them to the project, yocto first:

```sh
git clone https://github.com/MarekBykowski/mb-agent-yocto.git ~/fvp/repos/mb-agent-yocto
git clone https://github.com/MarekBykowski/mb-agent-fvp.git ~/fvp/repos/mb-agent-fvp
cd ~/fvp/yocto-new
mb-agent.sh add-layer ~/fvp/repos/mb-agent-yocto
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
LAYER.conf                 # NAME=fvp PRIORITY=10 DEPENDS=yocto
rules/fvp.md               # the project map, loaded in every session: Project facts, build and
                           # run, boot chain, the user's layer and forks, meta-arm fvp-base support
data/stages/fvp.md         # stages for /what-next: fork change, build, run, boot, target
data/review/fvp.md         # rules for /review-commit: meta-arm, the FVP clones
data/upstream/fvp.md       # for /upstream-proposals: where the local changes are
data/teach/u-boot.md       # learning path for /teach u-boot, /teach u-boot map, /recap u-boot
.learning/teach/*.md       # your progress, written by /teach; ignored by git, never pushed
skills/start/              # /start: how to build and run, and the next step
skills/boot-log/           # /boot-log: where the FVP boot stopped
skills/machine-options/    # /machine-options: fvp-base.conf, FVP_CONFIG, where to change them
```
