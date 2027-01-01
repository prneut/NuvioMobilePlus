<div align="center">

  <img src="https://nuvio.tv/assets/nuvio-app-logo-wordmark.webp" alt="Nuvio" width="320" />

  <p>
    A free, open-source media app for your phone, your desktop, and the TV you already own.
    <br />
    Bring your own sources. Nuvio turns them into a library with artwork, ratings, subtitles, and your place saved on every screen.
  </p>

  [Website](https://nuvio.tv) · [GitHub releases](https://github.com/prneut/NuvioMobilePlus/releases/latest) · [Support Nuvio](https://nuvio.tv/support)

</div>

## Nuvio Mobile Plus Fork

This fork (`Nuvio Mobile Plus`, currently built on official **Nuvio 1.1.0** stable as **v1.1.2**) brings additional enhancements on top of official Nuvio Mobile:
- **Dedicated Multi-Episode Series Download Screen**: Tapping download on any series brings up an intuitive selection screen to pick seasons and multi-select episodes for batch downloading with "Select All" / "Deselect All" options.
- **Sequential Rate-Limited Batch Downloader**: Intelligently processes batch episode downloads one at a time in chronological order, with built-in pacing buffers to prevent debrid and scraper rate-limiting.
- **Live In-App & Notification Batch Progress**: Real-time batch progress banners in the Downloads screen and Series Download screen, plus live episode count indicators (e.g. `(2 of 6)`) directly in the Android notification drawer.
- **Dedicated Auto-Download Scope Settings**: Choose completely separate stream providers, addons, and plugins for auto-downloading as opposed to auto-playing.
- **Autoplay Download Max File Size Limit**: Configurable max size slider in Stream Settings (default: 5 GB, customizable up to 20 GB or Unlimited) to prevent accidentally downloading huge 30GB+ remuxes.
- **1-Click Movie & Episode Download**: Direct download trigger on the details screen, poster zoom overlay, and season episode list.
- **Background Download Queue**: Downloads route directly to the native background scheduler without initiating playback.
- **Skip Next Controls**: Dedicated Next Episode player button in center player controls.
- **Custom In-App Updates**: Seamless update checks pointing to `prneut/NuvioMobilePlus`.

## Get Nuvio Mobile

- [Android APK (GitHub Releases)](https://github.com/prneut/NuvioMobilePlus/releases/latest)
- [Android on Google Play](https://play.google.com/store/apps/details?id=com.nuvio.app)
- iOS via AltStore or SideStore: add [this source URL](https://raw.githubusercontent.com/NuvioMedia/NuvioMobile/cmp-rewrite/store.json) in the app's Sources section, then install Nuvio.
- iOS beta builds: add [the beta source URL](https://raw.githubusercontent.com/NuvioMedia/NuvioMobile/cmp-rewrite/store-beta.json) instead to get pre-releases as well.

## Build from source

```bash
git clone https://github.com/prneut/NuvioMobilePlus.git
cd NuvioMobile
```

### Android

Android development requires Android Studio and the Android SDK.

```bash
./gradlew :androidApp:assembleFullRelease
```

### iOS

iOS development requires macOS and Xcode.

```bash
env NUVIO_IOS_DISTRIBUTION=full xcodebuild \
  -project iosApp/iosApp.xcodeproj \
  -scheme iosApp \
  -configuration Debug \
  -sdk iphonesimulator \
  -derivedDataPath build/ios-derived-full-simulator \
  CODE_SIGNING_ALLOWED=NO \
  build
```

The shared app is built with Kotlin Multiplatform and Compose Multiplatform.

## License

[GNU General Public License v3.0](./LICENSE)
