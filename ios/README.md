# iOS app and IPA release

`SonixLink.xcodeproj` is the native SwiftUI iOS app. It targets iOS 16 and later, supports iPhone and iPad, and has English and Japanese UI strings. It publishes current playback metadata, artwork, and remote transport controls to Control Center and the Lock Screen. Because SonixLink controls a separate player instead of rendering its audio on the iPhone, it keeps a zero-volume PCM audio carrier running while the remote player is playing. A mixable play-and-record session requests routing that carrier to the iPhone speaker so a multipoint Bluetooth headset can remain with the player. The carrier is deliberately kept active through route changes to preserve SonixLink as the Now Playing source; if iOS rejects the speaker override, the selected output route remains system-controlled and needs real-device verification. While the session is active, output-volume changes reported by iOS (including those from compatible Bluetooth accessory buttons) are mirrored to the player's volume; iOS still adjusts its own output volume and shows the HUD because it does not expose a public API for consuming volume-key events. Artwork retrieval retries failures with bounded backoff, uses synced thumbnails as a fallback, and downsamples covers into memory-cost-limited caches. On iOS 26 and later, custom surfaces use Liquid Glass; older supported iOS versions use material fallbacks. It uses the same Sonix Player HTTP API and downloaded SQLite library/thumbnail stores as the Android app.

## Open and build locally

1. Open `ios/SonixLink.xcodeproj` in Xcode 26 or newer (the source uses the iOS 26 Liquid Glass API behind availability checks).
2. Choose the `SonixLink` scheme and an iOS 16+ simulator or device.
3. Set a development team in **Signing & Capabilities** if you want to install a signed build on a physical device.

The app requests Local Network access because discovery and control happen over the player's Wi-Fi LAN. If permission was denied, enable **Settings → Privacy & Security → Local Network → SonixLink**. A host/IP and port field is also available when Bonjour discovery is unavailable.

## Bluetooth diagnostics (experimental)

The connection screen provides two Bluetooth checks. Tapping the RFCOMM option requests Bluetooth authorization through CoreBluetooth and scans for the SonixLink BLE service, showing the radio, permission, and scan result inline. This is a compatibility check for a possible BLE alternative—not an RFCOMM socket connection: iOS exposes no public API for arbitrary Bluetooth Classic RFCOMM, and the current player firmware exposes RFCOMM but no GATT service. The GATT option scans for the service UUID and, if found, connects long enough to enumerate its characteristics; GATT data transport remains unimplemented. Wi-Fi remains the working connection method. iOS does not require location permission for this Bluetooth scan.

## GitHub IPA release (no Apple Developer account required to build)

`.github/workflows/ios-ipa-release.yml` builds an **unsigned device IPA** on a macOS GitHub Actions runner and publishes it as a GitHub Release asset. No Apple signing certificate, provisioning profile, or App Store Connect API key is required.

- Run it from **Actions → iOS IPA GitHub Release → Run workflow** and enter a version such as `1.0.0` or the iOS label `1.2i`, or
- push a tag such as `ios-v1.0.0` or `ios-v1.2i` to build and publish that version automatically.

The Release is tagged `ios-v<VERSION>` and the asset is named `SonixLink-<VERSION>.ipa`. The `1.2i` label embeds the numeric app bundle version `1.2.0`. A 30-day Actions artifact is also retained.

**The IPA is unsigned and cannot be installed directly on an iPhone or iPad.** iOS requires the app to be signed; installing it requires re-signing with a certificate and provisioning profile. This build cannot be submitted to the App Store or TestFlight. The account-free GitHub Release is only a place to distribute the IPA file.
