# OreoBrowser for Android

**OreoBrowser** is an Android Chromium-based browser project with support for Chromium extensions, built on the open-source Titanium Browser / Vanadium foundation.

> OreoBrowser is an independent community fork. It is not affiliated with Google, Chrome, GrapheneOS, or the upstream Titanium Browser maintainers. The upstream browser engine and extension implementation retain their original licenses and attribution.

[![License](https://img.shields.io/badge/License-GPL--2.0-blue.svg)](LICENSE)

## Extension support

The upstream Chromium-based engine supports installing extensions from:
- [Chrome Web Store](https://chromewebstore.google.com/)
- [Opera Add-ons](https://addons.opera.com/)
- [Microsoft Edge Add-ons](https://microsoftedge.microsoft.com/addons/)

Local CRX and ZIP installation, and unpacked extension testing, are provided through the upstream Titanium Extension companion project. See its [installation instructions](https://github.com/jqssun/android-titanium-extension).

## Project status

This repository is the source-code fork and rebranding work-in-progress. A branded APK has **not** been built or tested yet. The Android browser engine is a full Chromium build, not a lightweight WebView wrapper.

## Building

The upstream build scripts and GitHub Actions workflow are retained as the basis for compiling Chromium. Chromium builds require substantial disk space, memory, and build time. The existing workflow defaults to a self-hosted runner; a standard GitHub-hosted runner may not have sufficient resources. Do not assume an APK exists until a workflow run completes successfully and its artifact or release is published.

For upstream build details and required signing configuration, see [the original build documentation](https://github.com/jqssun/android-titanium-browser#building). For local development, use the upstream documented toolchain and preserve all GPL-2.0 notices.

## Credits and licenses

OreoBrowser is based on [Titanium Browser for Android](https://github.com/jqssun/android-titanium-browser), which is based on [Vanadium](https://github.com/GrapheneOS/Vanadium) by GrapheneOS. Their code, patches, and notices remain subject to their respective licenses. See [LICENSE](LICENSE) and upstream notices before redistributing builds.
