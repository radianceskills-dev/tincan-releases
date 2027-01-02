<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.svg">
  <img alt="TinCan — the Android AI agent workbench by Radiance Skills Lab" src="assets/hero-light.svg" width="1280" height="320">
</picture>

<p align="center">
  <a href="https://github.com/radianceskills-dev/tincan-releases/releases"><img alt="Latest release" src="https://img.shields.io/github/v/release/radianceskills-dev/tincan-releases?style=flat-square&color=94b8e8&label=release" height="20"></a>
  <a href="https://github.com/radianceskills-dev/tincan-releases/releases"><img alt="Total downloads" src="https://img.shields.io/github/downloads/radianceskills-dev/tincan-releases/total?style=flat-square&color=d3f58a&label=downloads" height="20"></a>
  <a href="https://github.com/radianceskills-dev/tincan-releases/stargazers"><img alt="GitHub stars" src="https://img.shields.io/github/stars/radianceskills-dev/tincan-releases?style=flat-square&color=303640&label=stars" height="20"></a>
  <img alt="Platform: Android 7.0+ ARM64" src="https://img.shields.io/badge/Android_7.0%2B-ARM64-303640?style=flat-square&logo=android&logoColor=d3f58a" height="20">
  <img alt="Price: free" src="https://img.shields.io/badge/price-free-303640?style=flat-square" height="20">
</p>

**TinCan is an Android native AI agent app that turns an Android phone or tablet into a self-contained AI engineering workbench.** [What “Android native AI agent app” means — and how TinCan works](https://tincan.rdskills-lab.com/blog/android-native-ai-agent-app/) It pairs a real on-device Alpine Linux sandbox and multi-server SSH with MCP tools, reusable skills, offline GGUF models, and zero-context-loss switching across cloud OAuth and bring-your-own-key providers — free, ad-free, and local-first.

<p align="center">
  <a href="https://github.com/radianceskills-dev/tincan-releases/releases/download/v2.30.0/TinCan-v2.apk"><img alt="Download TinCan APK" src="https://img.shields.io/badge/Download_APK-2.30.0-d3f58a?style=for-the-badge&logo=android&logoColor=17210c&labelColor=191c22" height="34"></a>
</p>

<p align="center">
  <a href="https://github.com/radianceskills-dev/tincan-releases/releases/download/v2.30.0/TinCan-v2-Android-APK.zip">ZIP archive</a> ·
  <a href="https://github.com/radianceskills-dev/tincan-releases/releases">All releases</a> ·
  <a href="https://tincan.rdskills-lab.com/">Website</a> ·
  <a href="https://tincan.rdskills-lab.com/experience/">Interactive tour</a>
</p>

## Current Release

| Can label | |
| :-- | :-- |
| **Version** | 2.30.0 |
| **Build** | 101 · `com.shunmin.tincan` |
| **Net weight** | APK 147.1 MB · ZIP 144.4 MB |
| **Requires** | Android 7.0+ (API 24) · ARM64 (`arm64-v8a`) |
| **Bundles** | Offline OCR models (80+ languages, text & math) |
| **Seal (SHA-256)** | `8a6dd92c…dff00a71b` · full checksums below |

## What’s Inside

| | |
| :-- | :-- |
| 🤖 **Subagents** | Delegate tasks to up to 3 concurrent background subagents with per-profile models, isolated context, attachment/image sharing, and `@skill` support. |
| 🐧 **Sandbox & SSH** | On-device Alpine Linux with `/mnt/shared` storage access, plus multi-server SSH and durable background jobs (Conch) that survive disconnects. |
| 🧠 **Models & routing** | Offline GGUF inference (llama.cpp) and seamless switching across ChatGPT/OpenAI, Antigravity, Puter, OpenRouter OAuth and custom BYOK keys — in the same thread, no context loss. |
| 🔌 **MCP & skills** | Model Context Protocol servers (HTTP/SSE and stdio) and installable, pinnable `skills.sh` workflows. |
| 🎛️ **Modes & memory** | Plan (read-only), Build, and Pro multi-pass reasoning; two-tier persistent memory and full-text past-conversation search. |
| 📄 **Offline OCR & cutout** | Bundled offline OCR for text & math in 80+ languages (images & scanned PDFs), plus on-device background removal (Solid, Natural, Auto, Compare & ML Kit Object). |
| 🎙️ **Multimodal** | On-device Whisper speech-to-text, system/AI text-to-speech, PDF page-range inspection, and video frame slicing. |
| ⏱️ **Automation** | Cron background tasks, in-chat execution loops, and interactive HTML/JS artifacts rendered right in chat. |

<details>
<summary><b>Install on Android</b></summary>

<br>

1. Download [`TinCan-v2.apk`](https://github.com/radianceskills-dev/tincan-releases/releases/download/v2.30.0/TinCan-v2.apk), or the [ZIP archive](https://github.com/radianceskills-dev/tincan-releases/releases/download/v2.30.0/TinCan-v2-Android-APK.zip) and extract `TinCan-v2.apk`.
2. Tap the APK. If prompted, allow installs from your browser or file manager (**Install unknown apps**).
3. Open TinCan and pick a provider: sign in with OAuth, paste a BYOK key, or load a local GGUF model.


</details>

<details>
<summary><b>Verify Your Download</b></summary>

<br>

```text
Version:  2.30.0 (versionCode 101)
Package:  com.shunmin.tincan
APK:      TinCan-v2.apk (147,104,783 bytes)
SHA-256:  8a6dd92c4e8d7658c7830faaef6d1db474628e96aad2557260c0d1bdff00a71b

ZIP:      TinCan-v2-Android-APK.zip (144,395,193 bytes)
SHA-256:  75c4e0a026b534032c4eecbd21c45c3e0bca1d0440e354c9be182794b74408aa
```

```sh
sha256sum TinCan-v2.apk
```

</details>

<details>
<summary><b>Full Capability List</b></summary>

<br>

- Embedded Linux sandbox with full device-storage access (`/mnt/shared`).
- Multi-server SSH manager with durable background execution (Conch).
- Zero-context-loss switching across OAuth, BYOK, and offline GGUF models in one thread.
- MCP client with HTTP/SSE and stdio transports.
- Multi-agent subagent profiles (up to 3 parallel workers with independent models, context isolation, and attachment sharing).
- `skills.sh` manager with pinned versions, integrity checks, in-chat multi-file skill authoring, review-before-install, and ZIP import/export (no Local Sandbox required).
- Plan, Build, and Pro modes; two-tier memory; cron tasks and loops.
- Interactive artifacts: HTML/CSS/JS dashboards, diagrams, and calculators in chat.
- On-device Whisper STT and system/AI TTS.
- Bundled offline OCR (80+ languages, images & scanned PDFs, text & math) and background removal (Solid, Natural, Auto, Compare, and ML Kit Object).
- PDF and image inspection; video frame slicing.
- Sandbox exports, attachment handling, and backup inclusion.
- Multilingual UI: English, Arabic (RTL), Urdu (RTL), Hindi, Spanish, French, Chinese.

</details>

<details>
<summary><b>AI Providers</b></summary>

<br>

- **OAuth sign-in:** ChatGPT/OpenAI, Antigravity, Puter, OpenRouter.
- **Bring your own key:** any HTTPS OpenAI-compatible endpoint (OpenRouter, OpenAI, and others).
- **Offline:** local GGUF models via llama.cpp and on-device Whisper — no network, no markup.

</details>

## License

TinCan is **free, closed-source software** by Radiance Skills Lab. This repository hosts official Android releases, checksums, and issue tracking; the source code is private. See [`LICENSE`](LICENSE) for full terms of use.

## Links

| | |
| :-- | :-- |
| 🌐 **Website** | [tincan.rdskills-lab.com](https://tincan.rdskills-lab.com/) |
| 🧭 **Interactive tour** | [tincan.rdskills-lab.com/experience](https://tincan.rdskills-lab.com/experience/) |
| ⭐ **Reviews** | [Read & share reviews](https://tincan.rdskills-lab.com/review/) |
| 🧪 **Radiance Skills Lab** | [rdskills-lab.com](https://rdskills-lab.com/) |
| ✉️ **Support** | [support@rdskills-lab.com](mailto:support@rdskills-lab.com) |

---

<p align="center">
  <sub>Free · ad-free · local-first — sealed with care by <a href="https://rdskills-lab.com/">Radiance Skills Lab</a> 🥫</sub>
</p>
