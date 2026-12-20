# Xiaomi 15 Pro (haotian) recovery QA / 小米 15 Pro（haotian）恢复环境测试

[English](#english) · [简体中文](#简体中文)

## English

This fork adds two independent QA build branches for the **Xiaomi 15 Pro (haotian, Snapdragon SM8750)**. Both target the dedicated recovery partition and build `recovery.img`, not `boot.img` or `vendor_boot.img`.

| Recovery | Branch and builds | Expected outputs |
|---|---|---|
| OrangeFox | [haotian-orangefox-qa](https://github.com/crabcakes97/twrp_device_xiaomi_sm8750_sm8850/tree/haotian-orangefox-qa) · [Actions](https://github.com/crabcakes97/twrp_device_xiaomi_sm8750_sm8850/actions/workflows/haotian-orangefox.yml) | Minimal Android 16, full OrangeFox installer ZIP plus standalone `recovery.img` |
| PitchBlack (PBRP) | [haotian-pbrp-qa](https://github.com/crabcakes97/twrp_device_xiaomi_sm8750_sm8850/tree/haotian-pbrp-qa) · [Actions](https://github.com/crabcakes97/twrp_device_xiaomi_sm8750_sm8850/actions/workflows/haotian-pbrp.yml) | Unofficial [Android 16 community port](https://github.com/ampereforest/android_bootable_recovery_pbrp/tree/6d7e4bbd217ed5667e9a5bdc1fbc97cb46831287) on the minimal TWRP 16 manifest; standalone `recovery.img` |

English is the default. Simplified Chinese is selectable when the build passes the language checks. On a successful Actions run, open **Artifacts**. The OrangeFox installer ZIP is **inside** the Actions artifact archive; they are not interchangeable.

**QA only.** A successful build does not establish that it boots on the phone. QEMU checks cover rendering, padding, clipping, and English/Chinese layout where the ramdisk can run; they do not verify the real display, touch, decryption, or installation. Do not flash these builds on another SKU.

**QA maintainer:** chicken friend king ([@crabcakes97](https://github.com/crabcakes97)). Thanks to [lingqiqi5211 and upstream contributors](https://github.com/lingqiqi5211/twrp_device_xiaomi_sm8750_sm8850), [OrangeFox](https://gitlab.com/OrangeFox), and [PitchBlack Recovery Project](https://github.com/PitchBlackRecoveryProject).

### A dispatch from the Coop 🐔

The Poultry Council has one rule: a green checkmark isn’t a boot test. Waddle handles snack duty. Grandpa Stone, patron of Absolute Indifference, remains unmoved. 🐧🗿

## 简体中文

此分叉为 **小米 15 Pro（代号 haotian，骁龙 SM8750）** 提供两个独立的测试分支。两者均面向独立 Recovery 分区，生成 `recovery.img`，而非 `boot.img` 或 `vendor_boot.img`。

| 恢复环境 | 分支及构建 | 预期产物 |
|---|---|---|
| OrangeFox | [haotian-orangefox-qa](https://github.com/crabcakes97/twrp_device_xiaomi_sm8750_sm8850/tree/haotian-orangefox-qa) · [构建记录](https://github.com/crabcakes97/twrp_device_xiaomi_sm8750_sm8850/actions/workflows/haotian-orangefox.yml) | Android 16 精简源码；完整 OrangeFox 安装 ZIP 和独立的 `recovery.img` |
| PitchBlack（PBRP） | [haotian-pbrp-qa](https://github.com/crabcakes97/twrp_device_xiaomi_sm8750_sm8850/tree/haotian-pbrp-qa) · [构建记录](https://github.com/crabcakes97/twrp_device_xiaomi_sm8750_sm8850/actions/workflows/haotian-pbrp.yml) | 基于 TWRP 16 精简清单的非官方 [Android 16 社区移植版](https://github.com/ampereforest/android_bootable_recovery_pbrp/tree/6d7e4bbd217ed5667e9a5bdc1fbc97cb46831287)；独立的 `recovery.img` |

默认语言为英语。构建通过语言检查后，可在界面切换为简体中文。请在成功的 Actions 构建页面查看 **Artifacts（构建产物）**。OrangeFox 安装 ZIP 位于 Actions 外层压缩包内，两者不是同一个文件。

**仅供测试。** 构建成功不代表能在真机启动。如果恢复环境可在 QEMU 中运行，将检查画面渲染、界面边距、内容裁切以及中英文布局；这不能验证真机屏幕、触控、解密或安装。请勿在其他机型上刷入。

**测试分支维护者：** chicken friend king（[@crabcakes97](https://github.com/crabcakes97)）。感谢 [lingqiqi5211 和上游贡献者](https://github.com/lingqiqi5211/twrp_device_xiaomi_sm8750_sm8850)、[OrangeFox](https://gitlab.com/OrangeFox) 和 [PitchBlack Recovery Project](https://github.com/PitchBlackRecoveryProject)。

### 来自鸡舍的快报 🐔

家禽议会只有一条规矩：构建亮绿灯，不等于通过启动测试。企鹅 Waddle 负责零食，奉行「绝对淡定」的石头爷爷依旧纹丝不动。🐧🗿

---

## Upstream device-tree documentation / 上游设备树文档

# TWRP device tree for Xiaomi SM8750 / SM8850

## Devices

One tree serves both platforms; each image carries one of them and serves every device on it.

- `recovery/root/` holds what both platforms share.
- `recovery/root/platform/<platform>/` holds each platform's vendor stack, rc
  files, fstab and device variants.
- `/init.recovery.qcom.rc` imports `/platform/sku/${ro.boot.hardware.sku}.rc`,
  which pulls in that SKU's platform. At early-init the platform's
  `early.sh` hard links its files into place and sets the platform
  properties. The layer's `lib/` is the exception: it holds firmware for
  drivers that probe in first stage, so the build puts it straight into the
  ramdisk's `/lib`.
- Within a platform, `variant-script.sh` reads `ro.boot.hardware.sku` and sets
  the per-device properties.

Adding a device means adding its `platform/sku/<sku>.rc` as well as its
variant. A SKU without one boots TWRP without the vendor stack.

### SM8750

The WLAN chip is read from the kernel's cnss device tree node.

| SKU | Device | Weaver | WLAN |
| --- | --- | --- | --- |
| `dada` | Xiaomi 15 | Thales eSE | peach_v2 |
| `haotian` | Xiaomi 15 Pro | Thales eSE | peach_v2 |
| `xuanyuan` | Xiaomi 15 Ultra | Thales eSE | peach_v2 |
| `warsaw` | REDMI K90 Ultra | NXP eSE | kiwi_v2 |
| `annibale` | REDMI K90 / POCO F8 Pro | NXP eSE | kiwi_v2 |
| `miro` | REDMI K80 Pro / POCO F7 Ultra | NXP eSE | detected |
| `piano` | Xiaomi Pad 8 Pro | TEE (miweaver) | peach_v2 |

`piano` has no secure element: no eSE node in its device tree, so the eSE HAL
never finds one and nothing can reach an applet. Its weaver slots live in the
TEE and Xiaomi's own `android.hardware.weaver` is the service that reads them.

`piano` uses the panel's reported orientation; the device tree does not force
`persist.twrp.rotation`.

### SM8850

| SKU | Device | Weaver |
| --- | --- | --- |
| `pudding` | Xiaomi 17 | Thales eSE |
| `pandora` | Xiaomi 17 Pro | NXP eSE |
| `popsicle` | Xiaomi 17 Pro Max \* | NXP eSE |
| `nezha` | Xiaomi 17 Ultra | Goodix / Thales eSE (detected) |
| `byron` | Xiaomi 17 Max | NXP eSE |
| `myron` | REDMI K90 Pro Max / POCO F8 Ultra | NXP eSE |
| `athens` | REDMI K100 Pro / POCO F9 Pro | NXP eSE |
| `songyuan` | REDMI K100 Pro Max / POCO F9 Ultra | Thales eSE |

\* Primary SM8850 test device upstream

`nezha` has two secure-element variants. After the variant files are copied
and kernel modules are loaded, init runs
[`weaver-vendor.sh`](recovery/root/platform/sm8850/overlay/system/bin/weaver-vendor.sh).
It follows the stock `ro.special_edition` property: `true` selects Goodix,
`false` selects Thales. If Recovery does not have that property, the script
mounts the installed ROM's ODM read-only at a separate temporary mountpoint
and reads its `build.prop` imports to resolve the edition. It does not keep
a hardware-version table or use `/dev/st54spi_gpio` to select a vendor.
An unreadable or unsupported ROM configuration leaves the vendor unselected
and logs the reason. A successfully read stock configuration without the
edition property retains the stock Thales default.
[`init.recovery.sm8850.rc`](recovery/root/platform/sm8850/init/init.recovery.sm8850.rc)
then starts the matching services. The SKU script does not force a vendor
for `nezha`.

To check the selection in Recovery:

```sh
adb shell getprop ro.twrp.weaver
adb shell 'grep "weaver-vendor.sh:" /tmp/recovery.log'
```

This is hardware selection, not a fallback after a rejected password.
Both hardware variants still need device-specific decryption validation.

TWRP's haptics instance is fixed at build time to the SM8750 one
(`IVibrator/vibratorfeature`). The SM8850 service registers
`IVibrator/default`, so `vibrator_alias/` is preloaded into it and registers
the same binder under the SM8750 name as well.

`TW_INCLUDE_WIFI` defaults to `true`; this tree provides the WLAN stack for
SM8750 only.
SM8850 test releases disable the WLAN UI and exclude the supplicant modules
with a local build override; that override is not part of this tree.

The device tables describe the configured variants, not a complete test
matrix. Hardware testing on this branch includes `warsaw` and `piano`.

## Features

- [X] ADB
- [X] Decryption
- [X] Display
- [X] Fastbootd
- [X] Flashing
- [X] MTP
- [X] Sideload
- [X] USB-OTG
- [X] Vibrator
- [X] WLAN vendor stack (SM8750)

## Build it yourself

Use [TWRP-Test/platform_manifest_twrp_aosp](https://github.com/TWRP-Test/platform_manifest_twrp_aosp)
and place this branch at `device/xiaomi/sm8750`:

```sh
git clone -b twrp-16.0 https://github.com/lingqiqi5211/twrp_device_xiaomi_sm8750_sm8850.git device/xiaomi/sm8750
source build/envsetup.sh
export YARP_PLATFORM=sm8750
lunch twrp_sm8750-bp2a-eng
mka recoveryimage
```

Both platforms use the same lunch target. To build SM8850, select it before
lunch. When reusing an output directory from the other platform, clean the
installed files before building to avoid mixing platform contents:

```sh
export YARP_PLATFORM=sm8850
lunch twrp_sm8750-bp2a-eng
mka installclean
mka recoveryimage
```

`YARP_PLATFORM` defaults to `sm8750` and accepts only `sm8750` or `sm8850`.
Packaging selects that platform's fstab, keeps its platform layer and SKU
imports, and removes the other platform. Build separate images for the two
platforms; a single image does not serve both.

The product name remains `sm8750` in either case, so the image is written to
`${OUT_DIR:-out}/target/product/sm8750/recovery.img`. Copy it to a filename
that identifies the selected platform before switching builds.
