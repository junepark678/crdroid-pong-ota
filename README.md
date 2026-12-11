# crDroid for Nothing Phone (2) (Pong): personal OTA

These are unofficial crDroid 17.0 (Android 17) builds for the Nothing Phone (2), codename `Pong`.
They're built from the [Pong-Development](https://github.com/Pong-Development) device trees.

- `Pong.json` tells the built-in **Updater** (Settings → System → Updater) about the latest build.
- The update zips, plus `boot`/`dtbo`/`vendor_boot`/`recovery`/`vbmeta` images for first installs, are attached to [Releases](../../releases).
- A build pipeline publishes a new build automatically when crDroid, LineageOS or the device trees change, including the monthly Android security patches.

## Signing

Every build is signed with this project's private release key, and so is every app and system module in it. The phone only accepts system updates signed with that key. Recovery also keeps LineageOS's official key; LineageOS doesn't build for this device, and the update package checks the device name.

Release certificate SHA-256: `E7:C0:74:8C:26:4C:08:F9:D0:33:63:59:BB:32:69:E2:0B:29:18:79:D6:97:91:CD:8C:EF:C1:21:CC:21:E8:23`

## First install (from Nothing OS, or from any build with different keys)

Builds signed with a different key won't update in place, so this needs a clean install that wipes your data.

1. Update to the latest stock Nothing OS 4.1 and unlock the bootloader. Firmware isn't included in these zips.
2. Extract `Pong-images-<date>-<time>.zip` from the release, then run:
   ```
   fastboot flash boot boot.img
   fastboot flash dtbo dtbo.img
   fastboot flash vendor_boot vendor_boot.img
   fastboot flash recovery recovery.img
   fastboot reboot recovery
   ```
3. In recovery, choose **Factory reset → Format data / factory reset**, then **Apply update → Apply from ADB**, and run:
   `adb sideload crDroidAndroid-17.0-<date>-<time>-Pong-v<ver>.zip`
4. Reboot. Later updates arrive through the Updater app.

Check downloads against `SHA256SUMS` in each release.

## Notes

- The bootloader stays unlocked. Verified boot uses the device tree's test keys with verification disabled, so the signing key protects updates but not boot-time integrity.
- Each full update is about 2 GB. Builds are only published when crDroid, LineageOS or the device trees actually change.
