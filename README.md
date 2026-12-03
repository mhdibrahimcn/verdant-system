# verdant-system

Android system disks for the Verdant iOS app. On first launch the app downloads the `system.img` of the
release it was built with, from `releases/download/<release_id>/system.img`, and checks its size and SHA-256
against the values it carries before using it.

## Releases

### 20261203-los24-r33-v3304

- Size 1,096,052,736 bytes, SHA-256 `7c7b77a39227a7b314b25ddbae0c1a4858bbd97d39f46a4e6291e473672a003b`.
- Based on the LineageOS 24 (Android 17) release `20261201-los24-r33` published by the Kernarium project.
- Changes from that release, no source changes:
  - product, brand, model and manufacturer properties set to Verdant;
  - removed: MtpService, Tag, PartnerBookmarksProvider, usbd, SimpleSettingsConfig, adb_root, the AIDL lazy
    test servers and the boot animation files;
  - the changed partitions are repacked as EROFS (zstd); every other file is unchanged.

## Source and licences

The disk holds software under many licences, including the Apache License 2.0 and the GNU GPL; each
component's licence is in the image. The corresponding source is published by its projects:

- LineageOS 24: https://github.com/LineageOS
- Android Open Source Project: https://source.android.com
- Kernarium, which builds the original release and runs it: https://github.com/imxieyi/Kernarium (GPL-2.0)

Verdant made no changes to any program's source; the changes above are build-property edits and file
removals only.
