# Build Systems

This folder covers how embedded Linux images are built, configured, packaged, and maintained.

## Focus Areas

- Buildroot workflow and configuration
- Yocto concepts: layers, recipes, images, packages, SDK, BSP layers
- Cross-compilation, sysroot, toolchains, and target ABI awareness
- Package selection and root filesystem composition
- Reproducibility, dependency tracking, and release integration

## Why This Matters

Embedded Linux work often includes more platform and image integration than many developers expect. A feature is not complete until it is packaged into the image, configured correctly, and reproducible in the build system.

## Common Problems

- Application builds on the host but not in the image build system
- Missing libraries or wrong dependencies in the target filesystem
- Wrong toolchain or sysroot used during cross-build
- Kernel, rootfs, and package changes are not integrated consistently
- Yocto layer ordering or recipe overrides behave unexpectedly

## Suggested Notes

- `yocto-vs-buildroot.md`
- `yocto-layers-and-recipes.md`
- `cross-compilation-and-sysroot.md`
- `rootfs-package-integration.md`
- `common-build-failures.md`

## Practical Questions To Answer

- What is the difference between Buildroot and Yocto at a workflow level?
- What does a recipe do in Yocto?
- Why is a sysroot needed for cross-compilation?