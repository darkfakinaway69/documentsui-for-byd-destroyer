# Files (DocumentsUI) for BYD Destroyer

[Morphe](https://morphe.software) patch that runs **Google's Files** (DocumentsUI, the "Files" that comes with Android)
on **BYD head units** (DiLink, Android 10). The original needs Android 12.

## Install

1. Get **Files 17**, build **370401260** (`com.google.android.documentsui`, nodpi, Android 12+). Only this build works.
2. In Morphe Manager, add the patches file (`patches-0.0.1-dev-1.mpp`) or this repository as a patch source.
3. Patch with **Android 10 support** and install.
4. Open **Files** and allow storage access.

The car's own file picker stays as it is: this is a second app.

**Status:** 0.0.1-dev-1 has not been tested on a head unit yet.

## What the patch does

| Part | Why |
|---|---|
| Android 10 as the minimum | The original refuses to install below Android 12. |
| Replaces newer Android code | The app calls Android 11 and 12 code directly, which stops it on Android 10. |
| Own storage provider | Android opens its storage only to the system's file picker, so the app would be empty. The patch adds internal storage, Downloads, SD cards and USB drives. |
| Own provider names | The car's file picker already uses the original ones, and Android refuses a second app with them. |
| Fixed colors | Android 10 has no wallpaper colors: Android 12's default ones are used. |

## Limits

- **SD cards and USB drives are read-only** unless the head unit lets apps write to them: Android 10 doesn't by default.
  Copying from them and installing APKs works by reading.
- No eject button, and no files from other apps' storage (such as Drive): only system apps can do these.
- It doesn't replace the system's file picker in other apps.
- On a phone that already has this app as a system app, Android refuses the patched one (different signature).

## Build

`./gradlew :patches:buildAndroid`, or push to `main`: the GitHub workflow builds and publishes the release.

GPLv3. Compatible with Morphe; not made by the Morphe project. See [NOTICE](NOTICE).
