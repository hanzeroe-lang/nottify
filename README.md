<img src="BANNER.png" alt="Nottify — open-source lossless and FLAC player" width="100%">

# 🎧 Nottify

> Open-source, lossless music player built for sound quality and UI richness.

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Android](https://img.shields.io/badge/Android-8.0%2B-brightgreen)](https://developer.android.com)
[![Kotlin](https://img.shields.io/badge/Kotlin-1.9+-blue)](https://kotlinlang.org)
[![Compose Multiplatform](https://img.shields.io/badge/Compose%20Multiplatform-1.6+-purple)](https://www.jetbrains.com/lifecycle/)
[![Discord](https://img.shields.io/badge/Discord-Join%20us-7289DA)](https://discord.gg/nottify)

**Spotify with a glow-up.** ✨

Welcome to **Nottify** — an independent, open-source Android music player built around two things we care about deeply: **sound quality** and **UI richness**. 🎶 The goal is a polished, bug-free listening experience that feels great to use and sounds even better to hear.

> 🟢 **Open source** · 🎚️ **Lossless audio** · 🎨 **Modern custom UI** · 🤝 **Built with the community**

---

## ✨ Features

| Feature | Description |
|---------|-------------|
| 🎵 **Spotify Playlist Import** | Paste a public Spotify link and Nottify matches the tracks for you |
| 💿 **Lossless & FLAC Playback** | Bit-exact audio where your device and sources allow, with high-resolution output support |
| 🎛️ **Automix Analysis** | Live waveform, beat grid, overlap window, air/EQ curve, and fade envelope for seamless DJ-style transitions |
| 🪟 **Dynamic Mini Player** | Artwork-tinted mini player that follows what you play |
| 📊 **Nottify Wrapped** | Year-in-music story with shareable cards and a toggle for Wrapped cover adverts |
| 🎨 **Deep Customisation** | Accent colours, themes, player layouts, equaliser, and sleep timer |
| 🔊 **Wide Source Support** | YouTube Music, local files, WebDAV, SMB, radio, and community sources |
| 💬 **Discord Rich Presence** | Show what you're listening to on your Discord profile |
| 🔄 **In-App Updates** | Keep Nottify up to date without leaving the app |

---

## 🌙 Nottify Knightly (Nightly)

Want features before everyone else? **[Nottify Knightly](https://github.com/hanzeroe-lang/nottify-knightly)** is the nightly channel.

- 🧪 New features land in Knightly **first**, then come to stable once proven
- 📱 Separate app (`com.hanzeroe.nottify.knightly`) — install alongside stable Nottify
- 🔄 Each channel has its own Releases and in-app updates
- 🧱 Same source: a Knightly build can be promoted to stable by rebuilding the same commit

Get Knightly here: https://github.com/hanzeroe-lang/nottify-knightly/releases

---

## 📦 Downloads

Grab the latest signed APK from the [Releases page](../../releases). Both `arm64-v8a` and universal builds are published.

| Channel | Package | Minimum Android |
|---------|---------|-----------------|
| Stable | `com.hanzeroe.nottify` | 8.0 (API 26) |
| Knightly | `com.hanzeroe.nottify.knightly` | 8.0 (API 26) |

---

## 🛠️ Building from Source

### Prerequisites

- **Android Studio** Hedgehog or newer, or the Gradle command line
- **Android SDK** (API 26+)
- **JDK 17+**

### Setup

1. Clone the repository:

   ```bash
   git clone https://github.com/hanzeroe-lang/nottify.git
   cd nottify
   ```

2. Point `local.properties` at your Android SDK:

   ```properties
   sdk.dir=C:/Users/you/AppData/Local/Android/Sdk
   ```

   Or set the `ANDROID_HOME` / `ANDROID_SDK_ROOT` environment variable.

3. (Optional) Configure signing. Copy `keystore.properties.example` → `keystore.properties`, create your own keystore, and fill in the passwords. Without it you'll get an unsigned APK.

### Build Commands

```bash
# Stable Nottify (release)
./gradlew :app:assembleProdStableRelease

# Nottify Knightly (nightly release)
./gradlew :app:assembleProdNightlyRelease

# Debug build
./gradlew :app:assembleProdStableDebug
```

Output APKs are located in `app/build/outputs/apk/`.

---

## 🏗️ Project Structure

```
nottify/
├── app/                 # Android application module
├── backend/             # Backend services
├── desktopApp/          # Desktop (Compose Multiplatform) target
├── shared/              # Shared Kotlin Multiplatform code
├── sharedUi/            # Shared Compose Multiplatform UI
├── native/              # Native audio / DSP code
├── tool/                # Build and utility scripts
├── docs/                # Documentation
├── gradle/              # Gradle wrapper configuration
└── build.gradle.kts     # Root build script
```

---

## 🤝 Contributing

Nottify is built by the community, and we welcome contributions of all kinds — bug reports, feature ideas, translations, documentation, and code.

### How to Contribute

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/your-feature`
3. Make your changes and commit: `git commit -m "feat: your feature"`
4. Push to your fork: `git push origin feature/your-feature`
5. Open a Pull Request against `main`

Please read [CONTRIBUTING.md](CONTRIBUTING.md) for detailed guidelines, coding standards, and the pull request process.

### Code of Conduct

This project follows the [Contributor Covenant Code of Conduct](CODE_OF_CONDUCT.md). By participating, you agree to uphold it.

---

## 📄 License

Nottify is open source under the [MIT License](LICENSE). Use it, fork it, improve it — just keep the license notice.

---

## 🔗 Links

- [📖 Documentation](docs/)
- [📋 Contributing Guide](CONTRIBUTING.md)
- [🖥️ Desktop Build Guide](DESKTOP.md)
- [🔧 Additional Info](ADDITIONAL.md)
- [🌙 Nottify Knightly (Nightly)](https://github.com/hanzeroe-lang/nottify-knightly)
- [💬 Discord Community](https://discord.gg/nottify)
- [📦 Releases](../../releases)

---

Made with 💚 by the Nottify community.