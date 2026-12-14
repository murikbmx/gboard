# GboardWu prebuilt for LineageOS

Gboard 18.8.3.1022711984 (arm64-v8a) with Gboard Patches v5.1.0,
package `dev.jason.com.google.android.inputmethod.latin`.

Installed as a regular (non-privileged) presigned app in `/product/app`,
so updates signed by the same key install over it.

## Usage

Place this repo at `vendor/gboard`, e.g. via `.repo/local_manifests`:

```xml
<project path="vendor/gboard" name="murikbmx/gboard" remote="github" revision="main" />
```

and inherit it from the device makefile:

```make
$(call inherit-product-if-exists, vendor/gboard/gboard.mk)
```

## Updating

`.github/workflows/update-gboard.yml` checks the latest release of
[murikbmx/morphe-module](https://github.com/murikbmx/morphe-module/releases)
every 3 hours. When its `gboard-wu-v*-arm64-v8a.apk` differs from
`prebuilts/GboardWu.apk`, it downloads it, checks the SHA-256, package name and
signing certificate (it must match the current APK), updates this README and
commits. Run it by hand from the Actions tab; the `force` input accepts a
changed signing certificate.

To update right after a release, morphe-module can send a
`repository_dispatch` event of type `morphe-release` to this repo.

Manual update: replace `prebuilts/GboardWu.apk` with a newer build signed by
the same key.
