<img src="BANNER.png" alt="Nottify — open-source lossless and FLAC player" width="100%">

# 🎧 Nottify

**Spotify with a glow-up.** ✨

Welcome to **Nottify** — an independent, open-source Android music player built around two things we care about deeply: **sound quality** and **UI richness**. The goal is a polished, bug-free listening experience that feels great to use and sounds even better to hear. 🎶

> 🟢 **Open source** · 🎚️ **Lossless audio** · 🧊 **Liquid-glass UI** · 🤝 **Made with the community**

---

## 🚀 What makes Nottify different

- 🎵 **Import your Spotify playlists** — paste a public link and Nottify matches the tracks for you.
- 💿 **Lossless & FLAC playback** — bit-exact where your device and sources allow it, with high-resolution output support.
- 🎛️ **Automix analysis** — a live waveform, beat grid, overlap window, air/EQ curve and fade envelope for the next handoff. Drag the overlap box to shape the blend yourself.
- 🪟 **Dynamic mini player** — a living, artwork-tinted mini player that follows what you play.
- 🌊 **Liquid-glass interface** — frosted surfaces, smooth spring animations and rounded album art throughout.
- 📊 **Nottify Wrapped** — a year-in-music story with shareable cards, and the option to turn Wrapped cover adverts on or off.
- 🎨 **Deep customisation** — accent colours, themes, player layouts, equaliser and sleep timer.
- 🔊 **Wide source support** — YouTube Music, local files, WebDAV, SMB, radio and community sources.
- 🤖 **Discord Rich Presence** — show what you're listening to on your profile.
- 📱 **In-app updates** — checks GitHub Releases and installs new versions directly.

---

## 🤝 Collaboration

Nottify is developed in collaboration with **[Baraka-kileo](https://github.com/Baraka-kileo)**, who also builds **M.E.T.H**, a music app forked from BitChord.

- 🔗 Baraka-kileo: https://github.com/Baraka-kileo
- 🎧 M.E.T.H releases: https://github.com/Baraka-kileo/meth-releases

---

## 📦 Downloads

Grab the latest signed APK from the [Releases page](../../releases). Both `arm64-v8a` and universal builds are published.

- **Package:** `com.hanzeroe.nottify`
- **Android:** 8.0 (API 26) and above
- 🔄 Existing installs with the old package need a fresh install before updates can work.

---

## 🛠️ Building from source

1. Open the project in **Android Studio** (Hedgehog or newer).
2. Point `local.properties` at your Android SDK (`sdk.dir=...`) or set `ANDROID_HOME`.
3. Build a release:
   ```bash
   ./gradlew :app:assembleProdRelease
   ```
4. Signing is optional. Copy `keystore.properties.example` → `keystore.properties`, create your own keystore, and fill in the passwords. Without it you'll get an unsigned APK.

---

## 📄 License

Open source under the [MIT License](LICENSE). Use it, fork it, improve it — just keep the license notice. 💚


---

## ðŸŒ™ Nightly: Nottify Knightly

Want features before everyone else? **[Nottify Knightly](https://github.com/hanzeroe-lang/nottify-knightly)** is the nightly channel.

- ðŸ§ª New features land in Knightly **first**, then come to stable once proven.
- ðŸ“± It's a **separate app** (`com.hanzeroe.nottify.knightly`), so you can install it next to stable Nottify and use both.
- ðŸ”„ Each channel has its own Releases and in-app updates.
- ðŸ§± Both come from the **same source**. A Knightly build can be promoted to stable by rebuilding the same commit without the nightly flag â€” no manual copy of changes.

Get it here: https://github.com/hanzeroe-lang/nottify-knightly/releases

Build a nightly locally with:
```bash
./gradlew :app:assembleProdRelease -Pnightly=true
```