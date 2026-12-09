# Genie devices

Local manifests for devices that LineageOS does not support on Genie's
branch. Lineage-supported devices need nothing here: `breakfast <codename>`
fetches them through roomservice.

Each file is `<brand>/<codename>.xml` and lists, pinned to exact commits, the
device tree, its common tree, kernel and proprietary files. Files use the
`genie` and `github` remotes from [genie-rom/android](https://github.com/genie-rom/android).

| Device | File | Lunch target |
|---|---|---|
| Redmi Note 7 (lavender) | [xiaomi/lavender.xml](xiaomi/lavender.xml) | `lineage_lavender-cp2a-userdebug` |

## Use

In a tree synced from genie-rom/android:

```bash
git clone https://github.com/genie-rom/android_devices ~/android_devices
mkdir -p .repo/local_manifests
ln -s ~/android_devices/xiaomi/lavender.xml .repo/local_manifests/
repo sync -c
source build/envsetup.sh && breakfast lavender
```


## Rules

- Pin every project with `revision=`, and name the branch it tracks in `upstream=`.
- Prefer upstream repos; fork into genie-rom only to change something.
- When a second device shares a common tree or kernel, move those projects into
  their own file (for example `xiaomi/sdm660-common.xml`): repo fails if two
  local manifests list the same project.

## License

Apache License 2.0, see [LICENSE](LICENSE). The manifests only point at other
projects; each keeps its own license.
