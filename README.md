# MeterBridge firmware - test releases

Signed firmware update files (`.mbu`) for the Bluetooth version of [MeterBridge](https://github.com/2uk3y/MeterBridge). The MeterBridge phone app looks here for the newest release.

**These are test files for the author's own box.** A box takes only files signed with the key it was built with, so they do not work in other boxes. To use MeterBridge yourself, build the firmware from the source and sign it with your own key.

## Release rules

- One `.mbu` file for each release, with the name `sign_update.py` gives it: `meterbridge-ble-<version>-<build>.mbu`.
- Never a `.bin` file and never a `-CRASH-TEST` file.
- The app ignores drafts and pre-releases.

The files contain code from the Arduino core for ESP32 (LGPL-2.1), ESP-IDF and NimBLE-Arduino (Apache-2.0).
