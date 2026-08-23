<div align="right">

**English** | [简体中文](README_CN.md)

</div>

<div align="center">

<img src="docs/icon.png" width="140" alt="Kumone" />

# Kumone iOS 16

**Native NetEase Cloud Music client adapted for iOS 16**

[![Platform](https://img.shields.io/badge/platform-iOS%2016%2B-blue?logo=apple)](#installation)
[![Upstream](https://img.shields.io/badge/upstream-missuo%2Fkumone-black?logo=github)](https://github.com/missuo/kumone)
[![License](https://img.shields.io/badge/license-LGPL--3.0--only-orange)](LICENSE)

</div>

## About this fork

This project is modified from [missuo/kumone](https://github.com/missuo/kumone). It retains the main features of the upstream project while lowering the minimum iOS requirement from iOS 18 to **iOS 16.0**.

The compatibility work replaces iOS 17 Observation state management with `ObservableObject` / `@Published`, substitutes iOS 17/18-only SwiftUI APIs, and validates the complete arm64 iPhoneOS build using Xcode 16.4.

This repository focuses on the iOS 16-compatible edition. The original name, artwork, business logic, and upstream copyrights remain with the upstream author and contributors.

## Main features

- NetEase Cloud Music QR-code login with local cookie persistence and refresh
- Daily recommendations, playlists, radar playlists, charts, new albums, and artists
- Personal FM, liked tracks, and scrobbling
- AVPlayer playback with queue, shuffle, repeat-one, and repeat-all
- Standard through Hi-Res quality selection with automatic fallback
- Gray-track detection and third-party source matching
- Immersive now-playing screen with synced and translated lyrics
- Liked songs, playlists, albums, artists, recents, and cloud disk
- Playlist creation, removal, subscription, and track management
- Search across tracks, artists, albums, and playlists
- Background audio and lock-screen / Control Center Now Playing integration
- iPhone and iPad layouts with Simplified Chinese and English localization

## Device verification

The release IPA has been verified by the user on real hardware:

- Device: iPhone 13
- OS: iOS 16.0
- Installation: TrollStore
- Architecture: arm64
- Result: installation, launch, and main features work successfully

Account, network, and NetEase API conditions may still affect login, recommendations, or source resolution.

## Installation

1. Download `Kumone-iOS16-v0.2.3.ipa` from [Releases](https://github.com/lcmovie/kumone-ios16/releases/latest).
2. Open and install it with TrollStore on an iOS 16 device.
3. Launch the app and scan the login QR code with NetEase Cloud Music.

The IPA is an arm64 iPhoneOS build without a developer provisioning profile; TrollStore handles signing during installation.

## Building

Requires macOS and Xcode 16.4 or a compatible version:

```bash
xcodebuild \
  -workspace ios/KumoneIOS.xcworkspace \
  -scheme KumoneIOS \
  -configuration Release \
  -destination 'generic/platform=iOS' \
  CODE_SIGNING_ALLOWED=NO \
  build
```

The iOS 16.0 deployment target is defined consistently in `Package.swift`, `ios/KumoneIOSPackage/Package.swift`, `ios/project.yml`, and `ios/Config/Shared.xcconfig`.

## Upstream and license

- Upstream: [missuo/kumone](https://github.com/missuo/kumone)
- Compatibility baseline: Kumone `v0.2.3`
- License: [LGPL-3.0-only](LICENSE), with the [GPL-3.0](COPYING) text included

For learning and personal use only. Music data and rights belong to NetEase Cloud Music and the respective source platforms.
