# Review rules: U-Boot, TF-A, meta-arm

Read by `/review-commit` and `/upstream-proposals`. Paths are in the `fvp` container.

## U-Boot (`~/fvp/repos/u-boot`)

- Subject: `area: what it does`, e.g. `vexpress64: Enable VIRTIO_MMIO and RTC_PL031 in the base
  model` (see `git log --format=%s -- board/armltd/vexpress64`).
- Body: why; `Signed-off-by:` required.
- Checker: `./scripts/checkpatch.pl -g HEAD` (or `--git A..B`); U-Boot's `.checkpatch.conf` applies.
- Rules: `doc/develop/codingstyle.rst`, `doc/develop/sending_patches.rst`.
- Sending: mailing list `u-boot@lists.denx.de`, `git send-email` or `tools/patman/patman`;
  maintainers: `./scripts/get_maintainer.pl PATCH` (vexpress64: `board/armltd/vexpress64/MAINTAINERS`).

## TF-A (`~/fvp/repos/trusted-firmware-a`)

- Subject: Conventional Commits, `type(scope): what`, e.g. `feat(fvp): add cpu power control`,
  `fix(cpus): ...`; types `feat`, `fix`, `refactor`, `docs`, `chore`, ...
- Trailers: `Signed-off-by:` and `Change-Id:` (Gerrit commit-msg hook).
- Checker: `make checkpatch CHECKPATCH=PATH/linux/scripts/checkpatch.pl` (needs a Linux
  `checkpatch.pl`; `make checkcodebase` for the whole tree).
- Rules: `docs/process/commit-style.rst`, `coding-style.rst`, `coding-guidelines.rst`,
  `contributing.rst`.
- Sending: Gerrit, review.trustedfirmware.org (not email).

## meta-arm and other Yocto layers (`~/fvp/yocto-new/layers/meta-arm*`)

- Subject: `area/recipe: what`, e.g. `arm-bsp/u-boot: consolidate vexpress64 Kconfig patches for
  master`, `arm-bsp/fvp-base: use IMAGE_LINK_NAME ...` (see `git log --format=%s`).
- Every `.patch` file has `Upstream-Status:` (`Pending`, `Submitted [where]`, `Backport [link]`,
  `Inappropriate [reason]`, `Denied`) and `Signed-off-by:`.
- Checkers: `layers/openembedded-core/scripts/contrib/patchreview.py LAYERDIR` (Upstream-Status of
  every patch); `layers/openembedded-core/scripts/patchtest` (a patch against the rules).
- Rules: `layers/meta-arm/README.md` ("Mailing List", patch process).
- Sending: `meta-arm@lists.yoctoproject.org`, `git send-email`; a release branch goes in the
  subject: `[PATCH whinlatter]`. The user's notes: `layers/meta-arm-marek/mailing-list.md`.

## The user's own layer and forks

- `meta-arm-marek` and the fork branches are personal: their commits do not need upstream style.
  Review them for correctness, the `SRC_URI`/branch they point to, and leftovers.
- No code patches in `meta-arm-marek`: a change to U-Boot, TF-A or the kernel belongs in the fork.
  A new `.patch` in the layer is a finding.
