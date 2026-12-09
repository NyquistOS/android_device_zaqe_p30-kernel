# Prebuilt kernel for the ZAQE P30

Prebuilt MediaTek 6.6 kernel (Linux 6.6.56, Kleaf build, clang r510928),
used to boot LineageOS on the P30 until the Android Common Kernel port is
ready.

| File               | Contents                                                |
|--------------------|---------------------------------------------------------|
| `Image.gz`         | Kernel image                                            |
| `dtb/mt6765.dtb`   | SoC device tree                                         |
| `dtbo.img`         | Board overlay (ZAQE P30)                                |
| `kernel.config`    | Kernel configuration                                    |
| `modules/`         | Modules, split by partition, each with its `modules.load` |

## Source

These binaries are built from the GPL sources in:

| Repository                                          | Commit         |
|-----------------------------------------------------|----------------|
| `NyquistOS/android_kernel_zaqe_mt6765`              | `bab4547a0312` |
| `NyquistOS/android_kernel_zaqe_mt6765-modules`      | `0f17514889e5` |
| `NyquistOS/android_kernel_zaqe_mt6765-ext-modules`  | `8dedf12e1bcb` |

All three are on branch `nyquist-24.0`.

Modules under a proprietary license (fpsgo, eas_ext, isee) are not shipped.
Nothing in `modules.load` depends on them.

No UAPI headers are shipped. Userspace builds against bionic's kernel
headers, which come from a newer kernel and cover everything the P30's
HALs use. The 6.6 headers would clash with bionic (`sigaction`,
`sched_param`).
