# Mirage Vision for Android

An Android app that runs the **Cactus-Compute Mirage** image-understanding model locally on the phone.

## Features

- Select an image from the gallery or capture a new photo.
- Download the quantized `mirage.cact` model once (about 21.6 MB).
- Run inference locally after setup; no cloud inference API is used.
- Show the structured analysis returned by Mirage, including scene information, detected objects, text, relationships and events where present.
- Draw object bounding boxes over the selected image.
- Request segmentation polygons and inspect the complete JSON output.
- Choose among the model's documented languages: English, German, French, Spanish, Italian, Dutch and Polish.

## Build from this repository

The GitHub Actions workflow is:

`.github/workflows/build-from-zip.yml`

It extracts `MirageVision-Android.zip`, installs the Android SDK/NDK/CMake toolchain, fetches the official Cactus 4.0.0 Android ARM64 and ARMv7 static libraries from the pinned Hugging Face revision, verifies their SHA-256 checksums, and assembles a debug APK.

To build manually from GitHub:

1. Open the repository's **Actions** tab.
2. Select **Build Mirage Vision APK**.
3. Select **Run workflow** on the `main` branch.
4. Open the completed run and download the `Mirage-Vision-debug-APK` artifact.
5. Extract the artifact ZIP and install `app-debug.apk` on an Android device.

A push changing `MirageVision-Android.zip` or this workflow also starts a build automatically.

## Important notes

- The first launch requires internet access to download the model. Subsequent model inference is designed to work offline.
- The 21.6 MB figure is the model-weight file size, not the APK size. The APK also contains the Android app and native inference runtime.
- The workflow packages ARM64 and ARMv7 native libraries. Actual inference speed and memory use depend on the phone.
- Mirage's OCR reader supports Latin script; it does not read Devanagari Hindi.
- A successful CI build confirms compilation and artifact creation, not runtime correctness on every phone. Test the installed app on the target device before relying on it.
- Mirage and the Cactus runtime are distributed under Apache-2.0 as indicated by their upstream repositories. See `LICENSES.md` in the app archive and upstream notices for exact terms.

## Upstream

- [Mirage model](https://huggingface.co/Cactus-Compute/mirage)
- [Cactus Android runtime binaries](https://huggingface.co/Cactus-Compute/cactus/tree/main)
- [Cactus runtime source](https://github.com/cactus-compute/cactus)
