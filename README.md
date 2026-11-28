<img src="BANNER.png" alt="Nottify — open-source lossless and FLAC player" width="100%">

# 🎧 Nottify

**Spotify with a glow-up.** ✨

Welcome to **Nottify** — an independent, open-source Android music player built around two things we care about deeply: **sound quality** and **UI richness**. 🎶 The goal is a polished, bug-free listening experience that feels great to use and sounds even better to hear.

> 🟢 **Open source** · 🎚️ **Lossless audio** · 🧊 **Liquid-glass UI** · 🤝 **Built with the community**

---

## 🚀 What makes Nottify different

- 🎵 **Import your Spotify playlists** — paste a public link and Nottify matches the tracks for you
- 💿 **Lossless & FLAC playback** — bit-exact where your device and sources allow it, with high-resolution output support
- 🎛️ **Automix analysis** — live waveform, beat grid, overlap window, air/EQ curve and fade envelope for the next handoff. Drag the overlap box to shape the blend yourself
- 🪟 **Dynamic mini player** — a living, artwork-tinted mini player that follows what you play
- 📊 **Nottify Wrapped** — a year-in-music story with shareable cards, and a toggle for Wrapped cover adverts
- 🎨 **Deep customisation** — accent colours, themes, player layouts, equaliser and sleep timer
- 🔊 **Wide source support** — YouTube Music, local files, WebDAV, SMB, radio and community sources
- 💬 **Discord Rich Presence** and 🔄 **in-app updates**

---

## 🌙 Nightly: Nottify Knightly

Want features before everyone else? **[Nottify Knightly](https://github.com/hanzeroe-lang/nottify-knightly)** is the nightly channel. 🌙

- 🧪 New features land in Knightly **first**, then come to stable once proven
- 📱 It's a **separate app** (`com.hanzeroe.nottify.knightly`) — install it next to stable Nottify and use both
- 🔄 Each channel has its own Releases and in-app updates
- 🧱 Same source: a Knightly build can be promoted to stable by rebuilding the same commit — no manual copy of changes

Get it here: https://github.com/hanzeroe-lang/nottify-knightly/releases

---

## 📦 Downloads

Grab the latest signed APK from the [Releases page](../../releases). Both `arm64-v8a` and universal builds are published.

- **Stable package:** `com.hanzeroe.nottify`
- **Android:** 8.0 (API 26) and above

---

## 🤝 Collaboration

Developed with **[Baraka-kileo](https://github.com/Baraka-kileo)**, who also builds **M.E.T.H** — https://github.com/Baraka-kileo/meth-releases

---

## 🛠️ Building from source

1. Open the project in **Android Studio** (Hedgehog or newer), or build from the command line
2. Point `local.properties` at your Android SDK (`sdk.dir=...`) or set `ANDROID_HOME`
3. Build a release:

```bash
./gradlew :app:assembleProdStableRelease    # stable Nottify
./gradlew :app:assembleProdNightlyRelease   # Nottify Knightly
```

4. Signing is optional. Copy `keystore.properties.example` → `keystore.properties`, create your own keystore, and fill in the passwords. Without it you'll get an unsigned APK.

---

## 📄 License

Open source under the [MIT License](LICENSE). Use it, fork it, improve it — just keep the license notice. 💚
