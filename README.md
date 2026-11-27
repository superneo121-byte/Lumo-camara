<p align="center">
  <!-- Add badges for your own repository here -->
</p>

<h1 align="center">Lumo Camera</h1>
<p align="center">A free and open source camera app for Android written in Flutter and Dart licensed under the <a href="LICENSE">GPLv3</a></p>

<p align="center">
    <a href="https://github.com/YOUR_USERNAME/lumo_camera/releases/latest">
    <img src="https://fdroid.gitlab.io/artwork/badge/get-it-on.png"
    alt="Get it on F-Droid"
    height="80">
  </a>
</p>

<details open="open">
  <summary><h2 style="display: inline-block">Table of Contents</h2></summary>
  <ol>
    <li>
      About Lumo Camera
      <ul>
        <li><a href="#screenshots">Screenshots</a></li>
        <li><a href="#download">Download</a></li>
        <li><a href="#features">Features</a></li>
      </ul>
    </li>
    <li><a href="#roadmap">Roadmap</a></li>
    <li>
      <a href="#contributing">Contributing</a>
      <ul>
        <li><a href="#translate">Translate</a></li>
        <li><a href="#bug-reporting-or-feature-requests">Bug reporting or feature requests</a></li>
        <li><a href="#code">Code</a></li>
      </ul>
    </li>
    <li><a href="#packages-used">Packages used</a></li>
    <li><a href="#license">License</a></li>
  </ol>
</details>

# Screenshots
<p float="left">
  <img src="https://github.com/YOUR_USERNAME/lumo_camera/blob/master/fastlane/metadata/android/en-US/images/phoneScreenshots/1.png" alt="Screenshot 1" height="420">
  <img src="https://github.com/YOUR_USERNAME/lumo_camera/blob/master/fastlane/metadata/android/en-US/images/phoneScreenshots/2.png" alt="Screenshot 2" height="420">
  <img src="https://github.com/YOUR_USERNAME/lumo_camera/blob/master/fastlane/metadata/android/en-US/images/phoneScreenshots/3.png" alt="Screenshot 3" height="420">
  <img src="https://github.com/YOUR_USERNAME/lumo_camera/blob/master/fastlane/metadata/android/en-US/images/phoneScreenshots/4.png" alt="Screenshot 4" height="420">
</p>

# Download

You can download Lumo Camera on [F-Droid](https://github.com/YOUR_USERNAME/lumo_camera/releases/latest) by tapping on the badge below. Alternatively, download and install the apk directly from the GitHub [releases](https://github.com/YOUR_USERNAME/lumo_camera/releases) page. Downloading directly from the GitHub releases page will likely download a more recent version (if a new version was published recently) – notice though that the F-Droid and the GitHub versions aren't compatible with one another. You will need to reinstall the app; make sure you remember your settings.

[<img src="https://fdroid.gitlab.io/artwork/badge/get-it-on.png"
    alt="Get it on F-Droid"
    height="80">](https://github.com/YOUR_USERNAME/lumo_camera/releases/latest)
[<img src="https://raw.githubusercontent.com/YOUR_USERNAME/lumo_camera/master/.github/get-it-on-github.png"
    alt="Get it on GitHub"
    height="80">](https://github.com/YOUR_USERNAME/lumo_camera/releases/latest)

# Features

- Take pictures and record videos with your rear and front camera
- Privacy: No EXIF metadata saved by default when taking pictures (enable optionally in settings) – without ads, tracking, or unnecessary permissions
- Themes: Material Design with a Dark, Light, Black or system theme
- Multiple languages supported – [Contribute translating your language!](#translate)
- Zoom: Zoom with 2 fingers or with an optional slider
- Timer/Delay: Select a photo capture timer to get ready for your photo
- Flashlight modes: On at capture, Off, Auto, Always on
- Focus: Auto focus, locked focus and manual focus by touching the screen
- Exposure: Auto exposure, locked exposure and manual exposure with an optional slider
- Image compression: Set the compression amount in the settings
- Formats: Switch between 4 compression formats (JPEG, PNG, WebP, HEIC)
- Resolutions: Switch between different camera resolutions
- FPS: Switch between different video frame rates
- Save location: Choose your preferred save location
- Small size (<20 MB)
- Customizable: Open the settings to customize the app to your liking!

# Roadmap

- [ ] More supported languages (See [#translate](#translate) below)
- [ ] [Your features](https://github.com/YOUR_USERNAME/lumo_camera/issues)
- [ ] Flutter issue: [Allow custom resolution and aspect ratio](https://github.com/flutter/flutter/issues/45665) (Fix [#21](https://github.com/YOUR_USERNAME/lumo_camera/issues/21))
- [ ] Flutter issue: [Set custom frame rate and bit rate](https://github.com/flutter/flutter/issues/54339) (Fix [#21](https://github.com/YOUR_USERNAME/lumo_camera/issues/21))
- [ ] Flutter issue: [Switch between multiple cameras](https://github.com/flutter/flutter/issues/91247) (Fix [#18](https://github.com/YOUR_USERNAME/lumo_camera/issues/18))
- [ ] Flutter issue: [Manual focus distance](https://github.com/flutter/flutter/issues/111476) (Fix [#3](https://github.com/YOUR_USERNAME/lumo_camera/issues/3))
- [ ] Feature: Add integrated QR-Scanner (Fix [#32](https://github.com/YOUR_USERNAME/lumo_camera/issues/32))
- [ ] Settings: Add a search bar for the settings page
- [x] (Included in version 1.9.0) Theme: Add a black Dark mode for AMOLED screens
- [x] (Included in version 1.8.0) Feature: Add "photo capture at phone volume button press" as an option in settings
- [x] (Included in version 1.7.0) Flutter issue: [Flip camera while recording](https://github.com/flutter/flutter/issues/82467)
- [x] (Included in version 1.3.0) Feature: Add photo capture delay option
- [x] (Included in version 1.3.0) Feature: Add a capture sound as an option in settings
- [x] Check tablet support

# Contributing

These are the ways you can contribute to Lumo Camera:

## Bug Reporting or Feature Requests

Open an issue on GitHub: [Open issue](https://github.com/YOUR_USERNAME/lumo_camera/issues)

Remember to check for duplicates and try to give important information such as the app version, Android version, etc.

## Code

Feel free to send in a [pull request](https://github.com/YOUR_USERNAME/lumo_camera/pulls)! To get started with Flutter, follow this link: [https://docs.flutter.dev/get-started/install](https://docs.flutter.dev/get-started/install)

1. Clone this repository
2. Switch to the project's directory and run `flutter pub get` to get all necessary packages. To test the app, run the project in debug mode by selecting an Android device or emulator in your preferred Flutter IDE and running the app in debug mode
3. To build the final app, run the following command in your terminal: `flutter build apk` – the output apk will be generated at `lumo_camera/build/app/outputs/apk/release/`. To receive all localized strings, run `flutter gen-l10n`. If you'd like to get multiple apks by splitting them into different platforms (results in smaller sizes), use `flutter build apk --split-per-abi`.

# Packages used

The packages used for this app, also listed in the pubspec.yaml file. See their respective licenses.

Package | Use case
-|-
[camera](https://pub.dev/packages/camera) | Camera functionality
[device_info_plus](https://pub.dev/packages/device_info_plus) | Getting the Android version to adapt saving behaviour
[dynamic_color](https://pub.dev/packages/dynamic_color) | Getting the Android Material 3 dynamic color
[file_picker](https://pub.dev/packages/file_picker) | Picking the save path
[flutter](https://pub.dev/packages/flutter) | Flutter SDK
[flutter_image_compress](https://pub.dev/packages/flutter_image_compress) | Image compression and EXIF metadata removal
[flutter_localizations](https://pub.dev/packages/flutter_localizations) | Localization
[image](https://pub.dev/packages/image) | Ability to flip captured photos horizontally
[intl](https://pub.dev/packages/intl) | Localization
[native_device_orientation](https://pub.dev/packages/native_device_orientation) | Automatic orientation based on the phones sensor
[package_info_plus](https://pub.dev/packages/package_info_plus) | Display the programs version number
[permission_handler](https://pub.dev/packages/permission_handler) | Handling permissions
[provider](https://pub.dev/packages/provider) | State management (localization and themes)
[screen_brightness](https://pub.dev/packages/screen_brightness) | Maximum screen brightness option
[shared_preferences](https://pub.dev/packages/shared_preferences) | Saving app data like settings
[smooth_page_indicator](https://pub.dev/packages/smooth_page_indicator) | Page indicator in the onboarding screen
[url_launcher](https://pub.dev/packages/url_launcher) | Open the GitHub repository link inside the about menu
[video_player](https://pub.dev/packages/video_player) | Displaying a captured video inside the thumbnail
[wakelock_plus](https://pub.dev/packages/wakelock_plus) | Keeping the display always on

# License

This project is licensed under the [GNU General Public License Version 3](https://www.gnu.org/licenses/gpl-3.0.html). For details, see [LICENSE](LICENSE)


## License & credits

Lumo Camera is free software licensed under the GNU General Public License v3 (see `LICENSE`).
It is a rebranded derivative of [Libre Camera](https://github.com/iakdis/librecamera) by iakdis and contributors,
and keeps all of its original features. As required by the GPL, the original copyright and license notices are retained
and the complete source code must be made available to anyone you distribute the app to.
