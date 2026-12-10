# Genie for the Redmi Note 7 (lavender)

## Download

Latest build: **[lavender-20261210](https://github.com/genie-rom/android_devices/releases/tag/lavender-20261210)**

| File | What it is | SHA-256 |
|---|---|---|
| `genie-24.0-20261210-lavender.zip` | Genie, with Google apps | `7c186b9b997fca595fd1305a5489a6096640cf9c593c1583b00fc1d2badb22ef` |
| `genie-24.0-20261210-lavender-recovery.img` | Recovery that installs it | `ec4929f40cac3b8e3a39d56385b3b54cf4f5d13f266569f07bc207f3270bd793` |

Older builds: [all lavender releases](https://github.com/genie-rom/android_devices/releases?q=lavender&expanded=true).

Check a download before flashing:

```bash
shasum -a 256 genie-24.0-20261210-lavender.zip
```

## Before you start

- The bootloader must be unlocked (Xiaomi's Mi Unlock tool).
- Installing wipes the phone. Back up anything you want to keep.
- Genie builds lavender from crDroid's device sources, so use the firmware
  crDroid's lavender builds ask for.
- You need `adb` and `fastboot` ([Android platform tools](https://developer.android.com/tools/releases/platform-tools))
  and your own OpenAI API key, which Genie asks for during setup. Using the
  agent costs whatever OpenAI charges for it.

## Install

1. Boot into fastboot (power off, then hold Volume down and Power) and flash
   the recovery:
   ```bash
   fastboot flash recovery genie-24.0-20261210-lavender-recovery.img
   ```
2. Hold Volume up and Power until the recovery starts.
3. **Factory reset > Format data/factory reset.** Needed when coming from
   another ROM, or the phone will not boot.
4. **Apply update > Apply from ADB**, then on the computer:
   ```bash
   adb sideload genie-24.0-20261210-lavender.zip
   ```
5. **Reboot system now.** The first boot takes a few minutes.

To update later, repeat steps 2, 4 and 5 with the new zip (no format needed).

## Known issues

- Builds are signed with the public AOSP test keys, like most unofficial ROMs.
- Report problems on [GitHub issues](https://github.com/genie-rom/android_devices/issues).

## Sources

[manifest.xml](manifest.xml) pins the device, kernel and vendor trees this
build uses. The rest is [genie-rom/android](https://github.com/genie-rom/android).
