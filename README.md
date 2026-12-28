# Proprietary vendor blobs for Xiaomi 12 Pro Dimensity (daumier)

Unpinned proprietary vendor blobs for the **Xiaomi 12 Pro Dimensity** (`daumier`,
MT6983), extracted from stock firmware and prepared for AviumUI 17.2
(Android 17 QPR2) builds.

## Source firmware

| Field | Value |
|-------|-------|
| Build | `daumier-user 14 UP1A.231005.007 OS2.0.6.0.ULGCNXM release-keys` |
| Fingerprint | `Xiaomi/daumier/daumier:14/UP1A.231005.007/OS2.0.6.0.ULGCNXM:user/release-keys` |
| HyperOS | 2.0.6.0 (China) |
| Released | 2025-06-26 |
| Security patch | 2025-06-01 |

`OS2.0.6.0.ULGCNXM` is the **final** official firmware for daumier — the device
never received an Android 15/16 update, so this is the newest stock vendor base
available.

## Layout

The repository root is the `vendor/xiaomi/daumier` path in an Android source
tree:

```
proprietary/          # extracted blobs, mirroring the stock vendor partition
  vendor/
    bin/ etc/ firmware/ lib/ lib64/ thh/
Android.bp            # Soong modules for the blobs (generated)
Android.mk            # legacy make wrapper (generated)
BoardConfigVendor.mk  # included by the device tree's BoardConfig.mk
daumier-vendor.mk     # PRODUCT_COPY_FILES / PRODUCT_PACKAGES (generated)
```

`Android.bp` and `*.mk` are **generated** by `extract-files.py` — do not edit
them by hand. Re-run extraction instead.

## Regenerating

The blob list and fixups live in the device tree, not here:

- [`device/xiaomi/daumier/proprietary-files.txt`](../android_device_xiaomi_daumier/proprietary-files.txt) — file list
- [`device/xiaomi/daumier/extract-files.py`](../android_device_xiaomi_daumier/extract-files.py) — extraction + blob fixups

To regenerate, you need a stock dump with `/system` and `/vendor` side by side
(the `/system` content of a system-as-root image sits under `system/`):

```bash
cd device/xiaomi/daumier
./extract-files.py /path/to/stock-dump
```

This will:

1. Copy every file listed in `proprietary-files.txt` into `proprietary/`
2. Apply the Android 17 blob fixups (see below)
3. Regenerate `Android.bp` and the makefiles

### Android 17 compatibility fixups

Stock is Android 14 (vendor build is Android 12-era). To run it under an
Android 17 QPR2 framework, extraction freezes the old VNDK copies under
versioned sonames so they can coexist with the platform's own VNDK:

| Stock lib | Frozen copy |
|-----------|-------------|
| `libcodec2_hidl@1.0/1.1/1.2.so` | `*-v31.so` |
| `libcodec2_hidl_plugin.so` | `libcodec2_hidl_plugin-v31.so` |
| `libcodec2_soft_common.so` | `libcodec2_soft_common-v31.so` |
| `libcodec2_vndk.so` | `libcodec2_vndk-v31.so` |
| `libsfplugin_ccodec_utils.so` | `libsfplugin_ccodec_utils-v31.so` |
| `libstagefright_bufferqueue_helper.so` | `libstagefright_bufferqueue_helper-v35.so` |
| `libformatter.so` | `libformatter_mtk.so` |

Consumers (the MediaTek Codec2 stack, Dolby plugin, sensors HAL) get their
`DT_NEEDED` rewritten to point at the frozen copies. Other fixups cover
keymint/gnss NDK renames, `libbase_shim` / `libui_shim` / `libutils-v32`
shims (provided by `hardware/lineage/compat`) and a VINTF manifest version
bump (`manifest_media_c2_V1_1` → `V1_2`).

## Build integration

In the Android tree this repository must be checked out as `vendor/xiaomi/daumier`.
The device tree then picks it up via:

```make
# device/xiaomi/daumier/device.mk
$(call inherit-product, vendor/xiaomi/daumier/daumier-vendor.mk)

# device/xiaomi/daumier/BoardConfig.mk
include vendor/xiaomi/daumier/BoardConfigVendor.mk
```

## License

The files under `proprietary/` are proprietary to Xiaomi and their respective
vendors. They are **not** redistributable under an open-source license and are
provided here solely for building custom firmware for devices you own.

The generated `Android.bp` / `*.mk` files follow the same terms as the device
tree (Apache-2.0) where they contain no proprietary content.
