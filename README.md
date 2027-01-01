# android_device_samsung_universal8895-common

Common device tree for Samsung Exynos 8895 devices, prepared for **Evolution X 12.5** on **Android 17**, branch `cnb`. The primary bring-up target is the Galaxy S8 (`dreamlte`). The imported tree also still contains guards for `dream2lte` and `greatlte`.

This is an unofficial port. Hardware support is declared from the imported sources and has **not** been validated on a booted Evolution X system in this project.

## Role in the tree

Checked out to `device/samsung/universal8895-common`. This tree provides:

- common `BoardConfigCommon.mk` and `device-common.mk`
- HALs, init scripts, sepolicy, media/audio configs
- VINTF manifests
- kernel build flags for Linux 4.4.302

## Upstream sources

| Item | Source |
| --- | --- |
| Original common tree | [codeberg.org/universal8895/android_device_samsung_universal8895-common](https://codeberg.org/universal8895/android_device_samsung_universal8895-common), branch `lineage-23.2` |
| Last public common-tree activity used as baseline | merge `57bbd96d96`, 2 November 2026, `lineage-23.2` |
| Samsung hardware HALs | [codeberg.org/universal8895/android_hardware_samsung](https://codeberg.org/universal8895/android_hardware_samsung), `lineage-23.2` |
| SLSI sepolicy | [github.com/LineageOS/android_device_samsung_slsi_sepolicy](https://github.com/LineageOS/android_device_samsung_slsi_sepolicy), `lineage-24.0` |
| Kernel | `android_kernel_samsung_universal8895` |

## Changes in this repository

Local Android 17 bring-up patches already present in the working tree:

- Soong namespaces for `hardware/google/pixel/usb`, `hardware/google/pixel/power-libperfmgr`, and `hardware/lineage/generic-ims`
- Replacement of missing `PhhIms` / `Iwlan` / `QualifiedNetworksService` packages with `hardware/lineage/generic-ims`
- Removal of the missing `disable_configstore` package
- Local `camera_headers` header library, because Android 17 no longer ships that module
- Sepolicy: duplicate `genfscon` for `/devices/virtual/net` disabled because Android 17 already labels that path
- Kernel build flags: GCC 15.2 host/target flags required by this 4.4 tree on the current Lineage/Evolution build PATH

Repository hygiene for publication:

- `lineage.dependencies` replaced by `evolution.dependencies`
- vendor inherit switched to `inherit-product-if-exists`
- unused Phh IMS permission copy removed after the switch to generic IMS

## Hardware configuration kept from the imported tree

- ARM64 with 32-bit zygote secondary architecture
- `TARGET_BOARD_PLATFORM := exynos5`, `TARGET_SOC := exynos8895`
- non-A/B, AVB disabled
- vendor files copied to `system/vendor`
- separated DT, `dtbhtoolExynos`
- Broadcom BCM4361 Wi-Fi / Bluetooth
- Samsung fingerprint, NFC, GNSS, RIL, sensors, lights, vibrator, USB
- Mali graphics via proprietary blobs that must be extracted separately
- MobiCore TEE sepolicy flavor
- `VENDOR_SECURITY_PATCH := 2021-04-01`
- `SELINUX_IGNORE_NEVERALLOWS := true` remains set and is an open legacy issue

## Kernel integration

The common BoardConfig points at `kernel/samsung/universal8895` and `exynos8895-dreamlte_defconfig` is selected by the dreamlte BoardConfig. This 4.4 kernel is compiled with the ARM GNU GCC 15.2 toolchain named in BoardConfig, not with the current Lineage Clang defaults.

## Proprietary files

This repository does **not** ship Samsung blobs. Extraction lists remain in `proprietary-files.txt`. The public vendor repository contains the same lists plus stub makefiles.

`vndk/android.frameworks.schedulerservice@1.0.so` is an AOSP VNDK prebuilt kept because the imported tree installs it.

## Unfinished Android 17 work

- Bluetooth audio is still declared as HIDL `android.hardware.bluetooth.audio@2.0-impl`
- Health is still declared as HIDL 2.1
- Graphics still use HIDL composer 2.1 / allocator 2.0
- Radio still uses HIDL 1.4
- `PRODUCT_ENFORCE_VINTF_MANIFEST_OVERRIDE := true` remains
- IMS uses the Lineage generic IMS stack; VoLTE/VoWiFi are untested
- No claim is made that this tree currently produces a complete, bootable, daily-driver Evolution X image

## Additional sources outside this repository

`hardware/samsung` cannot be dropped in as a full replacement of the Evolution X project, because `hardware/samsung/nfc` is a separate Evolution X repository. The consumer IR HIDL service in the imported Samsung hardware tree targets `android.hardware.ir@1.0`, which Android 17 no longer provides. dreamlte itself does not declare IR.

## License

Imported makefiles keep their original LineageOS / Apache-2.0 headers. Kernel and Samsung proprietary licenses are handled in the kernel and vendor repositories.
