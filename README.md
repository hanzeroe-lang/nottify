<img src="BANNER.png" alt="Nottify — open-source lossless and FLAC player" width="100%">

# Nottify

**Spotify with a glow-up.**

Welcome to Nottify — an independent, open-source Android music player built around two things we care about deeply: **sound quality** and **UI richness**. The aim is a polished, bug-free listening experience that feels great to use and sounds even better to hear.

Open source · Lossless audio · Liquid-glass UI · Built with the community

## What makes Nottify different

- Import your Spotify playlists — paste a public link and Nottify matches the tracks
- Lossless & FLAC playback with high-resolution output support
- Automix analysis — live waveform, beat grid, overlap window, air/EQ curve and fade envelope
- Dynamic mini player that follows the playing artwork
- Nottify Wrapped — a year-in-music story with shareable cards, and a toggle for Wrapped cover adverts
- Deep customisation — accents, themes, player layouts, equaliser and sleep timer
- Wide source support — YouTube Music, local files, WebDAV, SMB, radio and community sources
- Discord Rich Presence and in-app updates

## Nightly: Nottify Knightly

New features land first in **[Nottify Knightly](https://github.com/hanzeroe-lang/nottify-knightly)**.

- Nightly gets every new feature before stable, while it is still being tested.
- It is a **separate app** (`com.hanzeroe.nottify.knightly`), so you can install it next to stable Nottify and use both.
- Each channel has its own Releases and in-app update checks.
- Both are built from the same source. A Knightly build can be promoted to stable by rebuilding the same commit with the stable task — no copying changes around.

Get Knightly: https://github.com/hanzeroe-lang/nottify-knightly/releases

Build locally:

```bash
./gradlew :app:assembleProdStableRelease    # stable Nottify
./gradlew :app:assembleProdNightlyRelease   # Nottify Knightly
```

## Downloads

Signed APKs are on the [Releases page](../../releases). Stable package: `com.hanzeroe.nottify`. Android 8.0 (API 26) and above.

## Collaboration

Developed with [Baraka-kileo](https://github.com/Baraka-kileo), who also builds M.E.T.H — https://github.com/Baraka-kileo/meth-releases

## Building from source

1. Open in Android Studio (Hedgehog or newer), or use the Gradle commands above.
2. Set `sdk.dir` in `local.properties`, or set `ANDROID_HOME`.
3. Signing is optional: copy `keystore.properties.example` to `keystore.properties` and add your own keystore. Without it you get an unsigned APK.

## License

Open source under the [MIT License](LICENSE).
