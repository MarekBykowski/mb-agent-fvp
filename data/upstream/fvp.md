# Upstream: where the local changes are

Read by `/upstream-proposals`. Paths are in the `fvp` container. How to send: `../review/yocto.md` and `../review/fvp.md`.

## Notes the user already wrote (read first, continue from them)

- `~/fvp/yocto-new/vexpress64-upstream-proposals.md`: ideas for U-Boot vexpress64 patches.
- `~/fvp/yocto-new/layers/meta-arm-marek/mailing-list.md`: how to send to meta-arm.

## Local changes

| Where | What | Upstream | Check upstream |
|---|---|---|---|
| `~/fvp/repos/u-boot`, branches `fvp-base`, `branch-v2026.07-rc2` (remote `github`) | commits on top of upstream | U-Boot (`origin` = source.denx.de) | `git fetch origin`; `git log --oneline origin/master..BRANCH`; `git cherry -v origin/master BRANCH` |
| `~/fvp/repos/trusted-firmware-a`, branches `lts-v2.10`, `master` (remote `github`) | commits on top of upstream | TF-A (`origin` = git.trustedfirmware.org) | `git fetch origin`; `git log --oneline origin/master..BRANCH` |
| `~/fvp/yocto-new/layers/meta-arm/meta-arm-bsp/recipes-bsp/u-boot/u-boot/fvp-base/*.patch` | meta-arm's U-Boot patches for fvp-base | U-Boot | `Upstream-Status:` in each; search U-Boot `origin/master` for the change (`git log -S`, `--grep`) |
| `~/fvp/yocto-new/layers/meta-arm/meta-arm/recipes-bsp/trusted-firmware-a/files/*.patch` | meta-arm's TF-A patches | TF-A | same, in TF-A |
| `~/fvp/yocto-new/layers/meta-arm/meta-arm-bsp/recipes-kernel/linux/*/fvp-base/*.patch` | meta-arm's kernel patches for fvp-base | Linux | `Upstream-Status:`; search Linux mainline |
| `~/fvp/yocto-new/layers/meta-arm`, branch `fvp-whinlatter` (remote `github`) | the user's commits on meta-arm | meta-arm (`origin` = git.yoctoproject.org) | `git fetch origin`; `git log --oneline origin/master..fvp-whinlatter` |

All patches with their status at once:
`layers/openembedded-core/scripts/contrib/patchreview.py -v layers/meta-arm`.

## Local only (not for upstream)

- `meta-arm-marek`: personal layer (recipes pointing at forks, `config-*.cfg`, lab recipes).
- Debug commits in the forks (e.g. `mb:` prints in U-Boot and TF-A, comments, breakpoints).
