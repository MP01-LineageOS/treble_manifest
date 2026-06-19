# MP01 LineageOS 23.2 Treble Manifest

Local manifest for the Minimal Phone MP01 LineageOS 23.2 / Android 16 GSI
build.

## Usage

Clone this repo into an initialized LineageOS 23.2 source tree:

```bash
git clone https://github.com/MP01-LineageOS/treble_manifest.git \
    .repo/local_manifests \
    -b lineage-23.2
```

Then sync with the manifest groups required by the build variant. The current
MP01 microG build path uses the `microg` group and `lineage_arm64_bmN4`.

## Notes

- `vendor/hardware_overlay` and `LineageOS_gsi` intentionally point at the
  MP01-owned `lineage-23.2` branches.
- `Phone` and `Messages` are not part of this manifest yet. The 23.2 image uses
  the dialer and messaging packages inherited from LineageOS/Treble until those
  app forks are integrated as explicit build inputs.
