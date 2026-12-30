# Wazen Player · Distribution notices

Copyright © 2026 Elhaj Elhaithem

The [MIT license](LICENSE) covers this repository’s documentation and the original MIT-licensed Wazen code distributed in compiled form. The Wazen development repository is private. Third-party components keep their own terms. Keep the applicable notices with redistributed copies.

La [licence MIT](LICENSE) couvre la documentation et le code original de Wazen sous licence MIT distribué sous forme compilée. Le dépôt de développement reste privé. Les composants tiers conservent leurs licences respectives. Conservez les mentions applicables lors de toute redistribution.

## Player 167 · Playlists 160 · Downloads 161

All six packages include Flutter and dependency notices in the Flutter asset named NOTICES.Z. The Downloads packages also include assets/notices. The Windows Downloads ZIP contains tools/licenses with the tool licenses, third-party credits and exact archive hashes.

## Wazen Downloads · Sources des composants tiers

The following upstream sources and build instructions are available at no charge. If a link stops working, please report the component, platform and release in [Issues](https://github.com/haithemelhadj/Wazen-Player-App/issues).

Les sources et instructions de compilation ci-dessous sont gratuites. Si un lien ne fonctionne plus, signalez le composant, la plateforme et la version dans [Issues](https://github.com/haithemelhadj/Wazen-Player-App/issues).

### Android

- FFmpegKit Audio 8.1.7 and FFmpeg n8.1.2, LGPLv3. [Source archive with build scripts](https://github.com/ffmpegkit-maintained/ffmpeg/archive/refs/tags/v8.1.7-lts-android.tar.gz) · [Android build and dependency recipes](https://github.com/ffmpegkit-maintained/ffmpeg/tree/v8.1.7-lts-android/android-8.1-lts) · [FFmpeg source](https://github.com/FFmpeg/FFmpeg/archive/refs/tags/n8.1.2.tar.gz).
- Python, Chaquopy, yt-dlp, QuickJS and supporting packages have separate notices in assets/notices. The FFmpegKit component notices include the codec and audio libraries.

### Windows x64

- FFmpeg and ffprobe, shared LGPLv3 build. [Exact FFmpeg source](https://github.com/FFmpeg/FFmpeg/archive/945159fc5ba05803b630b64bfe62ace6d50b85ad.tar.gz) · [Build scripts, patches and dependency recipes](https://github.com/FFmpeg-Builds/FFmpeg-Builds/archive/c749f2e6531ef8ff4b83c5babe7af739d5243aa6.tar.gz).
- yt-dlp 2026.12.12 runs as a separate executable under GPLv3 or later. [Source tarball](https://github.com/yt-dlp/yt-dlp/releases/download/2026.12.12/yt-dlp.tar.gz) · [Build scripts](https://github.com/yt-dlp/yt-dlp/tree/2026.12.12) · [Dependency notices and source contacts](https://github.com/yt-dlp/yt-dlp/blob/2026.12.12/THIRD_PARTY_LICENSES.txt).
- [Node.js v24.24.0 source](https://nodejs.org/dist/v24.24.0/node-v24.24.0.tar.gz) includes MIT and other third-party components.

### Replacing LGPL libraries

You may modify and replace LGPL components and reverse engineer the application to debug those changes. Keep compatible interfaces and filenames. On Windows, close Downloads and replace the shared libraries in a separate copy of the tools folder. On Android, use the Android 8.1 build scripts for your ABI, replace the matching shared libraries under lib in a copy of the APK, then zipalign and sign with your own key. Use an isolated device or profile and sign the player and plugins with the same test key for inter-app communication. Keep your original installation and data intact.

[GNU LGPL v3](https://www.gnu.org/licenses/lgpl-3.0.html) · [GNU GPL v3](https://www.gnu.org/licenses/gpl-3.0.html)
