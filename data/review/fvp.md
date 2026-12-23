# Review rules: meta-arm and the FVP setup

Read by `/review-commit` and `/upstream-proposals`, with the general rules of the yocto layer
(`data/review/yocto.md`: U-Boot, TF-A, Yocto layers, the user's layer). Paths are in the `fvp`
container.

## The clones

- U-Boot: `~/fvp/repos/u-boot` (vexpress64: `board/armltd/vexpress64`, maintainers in
  `board/armltd/vexpress64/MAINTAINERS`).
- TF-A: `~/fvp/repos/trusted-firmware-a` (FVP: `plat/arm/board/fvp`, scope `fvp`).

## meta-arm (`~/fvp/yocto-new/layers/meta-arm*`)

- Subject: `area/recipe: what`, e.g. `arm-bsp/u-boot: consolidate vexpress64 Kconfig patches for
  master`, `arm-bsp/fvp-base: use IMAGE_LINK_NAME ...` (see `git log --format=%s`).
- Rules: `layers/meta-arm/README.md` ("Mailing List", patch process).
- Sending: `meta-arm@lists.yoctoproject.org`, `git send-email`; a release branch goes in the
  subject: `[PATCH whinlatter]`. The user's notes: `layers/meta-arm-marek/mailing-list.md`.
