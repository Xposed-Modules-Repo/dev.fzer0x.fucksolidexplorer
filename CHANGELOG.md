# Changelog

All notable changes to **FuckSolidExplorer** will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.7] - 2025-02-23

### Added
- Full support for **Solid Explorer 3.6.6+** modern Kotlin licensing system.
- Interception of `LicensingManager` and `LicenseDetails` for `LicenseState.PREMIUM_PRO`.
- `FeatureGate` hooks to grant access to all premium features (Folder Encryption, Storage Analyzer actions, custom Icon Sets).
- `BackendApi` cloud function (`getLicenseState`) response spoofing.

### Fixed
- Feature lockouts on Solid Explorer 3.6.6+ caused by the new singleton licensing flow.
- Improved case-insensitive matching for ad and tracking domain blocking.

### Changed
- Target SDK updated to Android 16 (API Level 36).
- Synchronized `versionCode` (8) and `versionName` (`1.7`) across `build.gradle.kts` and `module.prop`.

## [1.6]

### Added
- Support for **libxposed API 102**.
- Stylish Jetpack Compose UI with 3D Status Card and Matrix Background.
- GitHub repository statistics display.

## [1.5]

### Added
- Privacy protection via fake `ANDROID_ID` and `Build.SERIAL` generation per session.
- Network-level ad-blocking hooking `InetAddress.getAllByName`.

## [1.0]

### Added
- Initial release with legacy `SELicenseManager` method interception.
