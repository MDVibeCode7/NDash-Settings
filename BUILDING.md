# Build NDash Settings

This is the standalone source for `one.ndash.settings` 1.0.0 (Android version code 1). The helper code, icons, NEMESIS descriptor and scripts are unchanged from [NDash v0.4.6](https://github.com/MDVibeCode7/NDash/tree/v0.4.6). This checkout builds the helper only. You do not need to clone the dashboard.

## Unsigned build

Use Bash, a full JDK 17 (including `jmods`), Android SDK Platform 19, Android Build Tools 35.0.0 and `zip`. Run from the repository root. Point `JAVA_HOME` to the JDK and `ANDROID_HOME` to your SDK. If needed, override the tool paths with `ANDROID_JAR` and `BUILD_TOOLS_DIR`.

```sh
bash scripts/build-radio.sh
```

Output: `build/NDash-Settings-1.0.0-unsigned.apk`. This does not sign, install or publish anything.

## Compare with the official build

Download the [signed APK](https://github.com/MDVibeCode7/NDash-Settings/releases/download/v1.0.0/NDash-Settings-1.0.0.apk) and verify it against the [published checksums](https://github.com/MDVibeCode7/NDash-Settings/releases/download/v1.0.0/NDash-Settings-1.0.0.sha256). With Python 3 and the Android Build Tools on your path, run:

```sh
apksigner verify --verbose --print-certs NDash-Settings-1.0.0.apk
apksigner verify --min-sdk-version 19 --max-sdk-version 19 NDash-Settings-1.0.0.apk
python3 scripts/verify-apk.py build/NDash-Settings-1.0.0-unsigned.apk NDash-Settings-1.0.0.apk
```

The Python comparison checks the compiled manifest, code and resources, not the signature or ZIP timestamps. A matching build does not grant access to the official dashboard. Both apps must be signed by the same signer and have the expected package names.

## NEMESIS packaging

With `unzip` and `shasum` available, supply an already signed helper APK:

```sh
bash scripts/package-radio.sh NDash-Settings-1.0.0.apk
```

`build/bundles/` contains the APK, checksums, the NEMESIS application ZIP and its USB installer. The packager checks APK identity and signature validity, not its relationship to a separately installed dashboard. ZIP timestamps can differ. Use the original [release files](https://github.com/MDVibeCode7/NDash-Settings/releases/tag/v1.0.0) for installation and Store submission. Never put signing material in the source tree.
