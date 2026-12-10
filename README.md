# Genie devices

Every device Genie builds for: where to download it, how to install it, and,
for devices LineageOS does not support on Genie's branch, the local manifest
that builds it.

## Download

| Device | Download and install |
|---|---|
| Redmi Note 7 (lavender) | [xiaomi/lavender](xiaomi/lavender) |
| Android emulator (x86_64, arm64) | [emulator](emulator) |

Images are published as [releases](https://github.com/genie-rom/android_devices/releases)
of this repo, tagged `<device>-<date>` (for example `lavender-20261210`).

## Layout

One folder per device, `<brand>/<codename>/` (the emulator is `emulator/`):

- `README.md`: the latest download, checksums, install steps, known issues.
- `manifest.xml`: only for devices Lineage does not support. It lists, pinned
  to exact commits, the device tree, its common tree, kernel and proprietary
  files, using the `genie` and `github` remotes from
  [genie-rom/android](https://github.com/genie-rom/android).
  Lineage-supported devices need none: `breakfast <codename>` fetches them
  through roomservice.

| Device | Manifest | Lunch target |
|---|---|---|
| Redmi Note 7 (lavender) | [xiaomi/lavender/manifest.xml](xiaomi/lavender/manifest.xml) | `lineage_lavender-cp2a-userdebug` |
| Android emulator | none (Lineage's SDK products) | `lineage_sdk_phone_x86_64-cp2a-userdebug`, `lineage_sdk_phone_arm64-cp2a-userdebug` |

## Use

In a tree synced from genie-rom/android:

```bash
git clone https://github.com/genie-rom/android_devices ~/android_devices
mkdir -p .repo/local_manifests
ln -s ~/android_devices/xiaomi/lavender/manifest.xml .repo/local_manifests/lavender.xml
repo sync -c
source build/envsetup.sh && breakfast lavender
```


## Releasing a build

1. Create a release tagged `<device>-<date>` with the image files, named
   `genie-24.0-<date>-<device>...`, and their SHA-256 in the notes.
2. Point the device's README at the new tag and update its checksums.

## Rules

- Pin every project with `revision=`, and name the branch it tracks in `upstream=`.
- Prefer upstream repos; fork into genie-rom only to change something.
- When a second device shares a common tree or kernel, move those projects into
  their own file (for example `xiaomi/sdm660-common/manifest.xml`): repo fails if two
  local manifests list the same project.

## License

Apache License 2.0, see [LICENSE](LICENSE). The manifests only point at other
projects; each keeps its own license.
