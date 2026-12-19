# crDroid for Nothing Phone (2) (Pong): personal OTA

These are unofficial crDroid 17.0 (Android 17) builds for the Nothing Phone (2), codename `Pong`.
They're built from the [Pong-Development](https://github.com/Pong-Development) device trees.

- `Pong.json` tells the built-in **Updater** (Settings → System → Updater) about the latest build.
- The update zips, plus `boot`/`dtbo`/`vendor_boot`/`recovery`/`vbmeta` images for first installs, are attached to [Releases](../../releases). An update zip over GitHub's 2 GiB file limit is attached as `<zip>.part00`, `<zip>.part01`, …; the Updater app downloads and joins the parts by itself.
- A build pipeline publishes a new build automatically when crDroid, LineageOS or the device trees change, including the monthly Android security patches.

## Signing

Every build is signed with this project's private release key, and so is every app and system module in it. The phone only accepts system updates signed with that key. Recovery also keeps LineageOS's official key; LineageOS doesn't build for this device, and the update package checks the device name.

Release certificate SHA-256: `E7:C0:74:8C:26:4C:08:F9:D0:33:63:59:BB:32:69:E2:0B:29:18:79:D6:97:91:CD:8C:EF:C1:21:CC:21:E8:23`

## Verified boot

Every build is also signed with this project's own Android Verified Boot (AVB) key (RSA-4096). That covers vbmeta, boot, recovery, vbmeta_system and vbmeta_vendor, and dm-verity is enforced. The key's ID is `sha256(avb_pkmd.bin)`, which a relocked phone shows on its yellow boot screen:

`033a796d69281d7d4815ff1804836b47301e6a886bad7e696b4f1ab1f6481723`

The bootloader can stay unlocked. Relocking it with this key is optional; the steps are in the maintainer's notes.

## First install (from Nothing OS, or from any build with different keys)

Builds signed with a different key won't update in place, so this needs a clean install that wipes your data.

1. Update to stock Nothing OS **B4.1-261014-1615** and unlock the bootloader. Each release names the Nothing firmware it ships in its notes. **Don't install over stock firmware that is newer than that.** Every update writes its own firmware, and a firmware downgrade can hard-brick a Qualcomm phone.
2. Extract `Pong-images-<date>-<time>.zip` from the release, then run:
   ```
   fastboot flash boot boot.img
   fastboot flash dtbo dtbo.img
   fastboot flash vendor_boot vendor_boot.img
   fastboot flash recovery recovery.img
   fastboot flash vbmeta vbmeta.img
   fastboot reboot recovery
   ```
   `vbmeta.img` is new: it pairs the images above with this project's verified-boot key. Don't flash it with `--disable-verity` or `--disable-verification`. The images zip carries no firmware; the update zip installs it in step 3.
3. In recovery, choose **Factory reset → Format data / factory reset**, then **Apply update → Apply from ADB**, and run:
   `adb sideload crDroidAndroid-17.0-<date>-<time>-Pong-v<ver>.zip`
   This writes the whole system, including Nothing's firmware, to the other slot and switches to it.
   If the release has `….zip.part00`, `….zip.part01`, … instead of one update zip, join the parts on your computer before this step and check the result. The release notes give the exact commands:
   ```
   cat crDroidAndroid-17.0-<date>-<time>-Pong-v<ver>.zip.part* > crDroidAndroid-17.0-<date>-<time>-Pong-v<ver>.zip
   sha256sum -c --ignore-missing SHA256SUMS
   ```
   On Windows: `copy /b <zip>.part00 + <zip>.part01 <zip>`, then `certutil -hashfile <zip> SHA256`.
4. Reboot. Later updates arrive through the Updater app.

Check downloads against `SHA256SUMS` in each release.

## Notes

- Each update includes Nothing's firmware (modem, TrustZone/KeyMint, bootloader) at the version named in the release notes. That firmware keeps getting security fixes with the updates, even on a relocked phone, which can't flash anything with fastboot.
- Developer options shows **OEM unlocking** again. Leave it on: it's the way back if a relock ever goes wrong.
- Each full update is about 2.1 GB. Builds are only published when crDroid, LineageOS or the device trees actually change.
