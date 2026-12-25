# Aurynk (Flatpak)

This repository contains the Flatpak manifest for **Aurynk**.

* **Upstream Project:** [IshuSinghSE/aurynk](https://github.com/IshuSinghSE/aurynk)
* **Report Issues:** [Upstream Issue Tracker](https://github.com/IshuSinghSE/aurynk/issues)

## 📦 Build Strategy

This package uses a **hybrid build strategy** to satisfy Flathub requirements while avoiding massive build dependencies:

1.  **Scrcpy:** The C client is built from source (using Meson) to ensure native performance and architecture compatibility. The Java server (`scrcpy-server.jar`) is downloaded as a prebuilt binary because the Android SDK is not available in the Flatpak build environment.
2.  **ADB:** x86_64 uses the official Google `platform-tools` binary. Google publishes none for ARM64, so `aarch64` builds `adb` from source (`android-tools`).

### Architecture Support
`x86_64` and `aarch64` (ARM64).

## 🛠 Building Locally

To test this package locally:

```bash
# 1. Install the GNOME runtime, SDK and Java extension
git submodule update --init
flatpak install flathub org.gnome.Platform//51 org.gnome.Sdk//51 org.freedesktop.Sdk.Extension.openjdk21

# 2. Build
flatpak-builder --force-clean build-dir io.github.IshuSinghSE.aurynk.yml

# 3. Install & Run
flatpak-builder --user --install --force-clean build-dir io.github.IshuSinghSE.aurynk.yml
flatpak run io.github.IshuSinghSE.aurynk