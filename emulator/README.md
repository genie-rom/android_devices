# Genie for the Android emulator

Try Genie without flashing a phone. The emulator comes with Android Studio.

## Download

Latest build: **[emulator-20261210](https://github.com/genie-rom/android_devices/releases/tag/emulator-20261210)**

| File | For | Google apps | SHA-256 |
|---|---|---|---|
| `genie-24.0-20261210-emulator-x86_64.zip` | Intel and AMD computers | No | `c826990e8f86315b88a5e94ed3417c818d4693bf84a2ccd968d83c67c5eb0db1` |
| `genie-24.0-20261210-emulator-arm64.zip` | Apple Silicon Macs | Yes | `6ac959c17a5cdd6e813326fb06604547987d498f42586b86ab039e52f4e4b818` |

Pick the one that matches your computer: the emulator runs only images of
its own CPU architecture. Older builds: [all emulator releases](https://github.com/genie-rom/android_devices/releases?q=emulator&expanded=true).

## Install

The steps use the x86_64 image; for arm64 replace `x86_64` with `arm64` in the
names and `x86_64` with `arm64-v8a` in the paths (the `hw.cpu.arch` line
becomes `arm64`).

1. Unzip the image into the SDK (Android Studio's default SDK path on macOS
   shown; use yours):
   ```bash
   export ANDROID_HOME="$HOME/Library/Android/sdk"
   mkdir -p "$ANDROID_HOME/system-images/android-37.0/genie"
   unzip genie-24.0-20261210-emulator-x86_64.zip -d "$ANDROID_HOME/system-images/android-37.0/genie"
   ```
2. Create the virtual device:
   ```bash
   mkdir -p ~/.android/avd/genie.avd
   cat > ~/.android/avd/genie.ini <<EOF
   avd.ini.encoding=UTF-8
   path=$HOME/.android/avd/genie.avd
   target=android-37.0
   EOF
   cat > ~/.android/avd/genie.avd/config.ini <<EOF
   avd.ini.encoding=UTF-8
   avd.ini.displayname=Genie
   abi.type=x86_64
   hw.cpu.arch=x86_64
   image.sysdir.1=system-images/android-37.0/genie/x86_64/
   tag.id=lineage
   tag.display=Genie
   disk.dataPartition.size=8G
   hw.ramSize=4096
   hw.cpu.ncore=4
   hw.gpu.enabled=yes
   hw.gpu.mode=auto
   hw.keyboard=yes
   hw.mainKeys=no
   hw.audioInput=yes
   hw.lcd.width=1080
   hw.lcd.height=2400
   hw.lcd.density=420
   EOF
   ```
3. Start it:
   ```bash
   "$ANDROID_HOME/emulator/emulator" -avd genie
   ```
   It also shows up in Android Studio's Device Manager.

Setup asks for your own OpenAI API key. Using the agent costs whatever OpenAI
charges for it. To talk to Genie, allow the emulator to use your microphone.

## Known issues

- **x86_64:** after setup, hand mode can come up without the status bar,
  home or recents buttons. Restart the emulator once and they come back.
- **arm64:** not tested by us yet (built on an Intel machine). If you try it
  on Apple Silicon, please report how it went.
- Builds are signed with the public AOSP test keys.
- Report problems on [GitHub issues](https://github.com/genie-rom/android_devices/issues).
