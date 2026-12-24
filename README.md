<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/assets/medusa-logo-dark.svg" />
  <img src=".github/assets/medusa-logo-light.svg" width="440" alt="Medusa Streaming Engine" />
</picture>

### The self-hosted IPTV / OTT streaming engine

Ingest, transcode, protect and deliver live TV and VOD at scale — the full signal path from source to subscriber, running entirely on **your own servers**.

[![Website](.github/assets/badges/website.svg)](https://medusa-engine.com)
[![Documentation](.github/assets/badges/docs.svg)](https://docu.medusa-engine.com)
[![Status](.github/assets/badges/status.svg)](https://medusa-engine.com/status)

![Platform](.github/assets/badges/platform.svg)
![GPU](.github/assets/badges/gpu.svg)
![DRM](.github/assets/badges/drm.svg)
![Licence](.github/assets/badges/licence.svg)

**[Website](https://medusa-engine.com)** · **[Features](#-features)** · **[Why Medusa](#-why-operators-choose-medusa)** · **[Comparison](#-medusa-vs-the-alternatives)** · **[Get started](#-get-started)**

</div>

---

> [!NOTE]
> This repository is an **informational overview** of Medusa Streaming Engine. It contains **no source code**. For the product, live demo, pricing and full documentation visit **[medusa-engine.com](https://medusa-engine.com)**.

## What is Medusa?

**Medusa Streaming Engine** is a complete, self-hosted platform for building and running an IPTV / OTT service. It covers the entire pipeline — ingesting any source, transcoding on CPU or GPU, protecting content with broadcast-grade DRM, and delivering adaptive streams through a built-in private CDN — all on Linux servers **you** control.

No per-stream cloud bills. No vendor lock-in. Your infrastructure, your data, your margins.

## 🎬 See Medusa in action

<div align="center">

[![Watch the Medusa Streaming Engine opener](.github/assets/youtube-opener.jpg)](https://youtu.be/EFeJDMObN34)

**[▶ Watch the 30-second opener on YouTube](https://youtu.be/EFeJDMObN34)**

</div>

## ⭐ Why operators choose Medusa

- **🏠 Own your infrastructure** — runs on your own Linux servers, on-prem or in any datacenter. Your streams and subscriber data never leave your estate.
- **⚡ GPU transcoding built in** — hardware-accelerated live transcoding on NVIDIA (NVENC), Intel (Quick Sync & Arc) and AMD (VAAPI), with adaptive bitrate and reusable profile presets.
- **🔒 Broadcast-grade protection** — multi-DRM (CENC/CBCS) with automatic key rotation and a built-in ClearKey server keep premium content under your control.
- **🌐 Scale with clustering** — one control plane, many edge nodes. Build your own private CDN and push delivery close to viewers.
- **🖥️ Modern control panel** — a fast, responsive admin with light & dark themes — not a dated legacy UI.
- **💶 One licence per server** — a single flat licence per server unlocks **every feature with no limits**. Priced per server — never per stream, channel or viewer.

## 🧩 Features

<table>
<tr>
<td width="50%" valign="top">

### 📡 Ingest
- Satellite / DVB input with SoftCAM (ECM) support
- HLS, RTMP, SRT, UDP/RTP, HTTP sources
- Capture devices (V4L2) and file sources
- Automatic reconnection & offline fallback

### 🎛️ Transcoding
- GPU-accelerated: NVIDIA NVENC · Intel Quick Sync & **Arc** · AMD VAAPI
- Adaptive bitrate (ABR) ladders
- Reusable, GPU-pinned profile presets
- Multi-track audio, bundled portable FFmpeg

### 🔐 Protection & DRM
- Widevine, PlayReady & ClearKey (CENC / CBCS)
- Session watermark on the built-in player (viewer ID · IP · time)
- Automatic key rotation
- Logo removal (computer-vision delogo)

</td>
<td width="50%" valign="top">

### 🚀 Delivery & CDN
- HLS & MPEG-DASH output
- Built-in private CDN with edge nodes
- HTTPS stream URLs (automatic Let's Encrypt)
- Time-shift (configurable live delay)

### 🎬 VOD & EPG
- Movies & series VOD library
- EPG with automatic channel matching
- Per-country EPG auto-load
- Mosaic / multiview channels

### 🛠️ Operations & management
- Resellers, users & subscriber lines
- One-command installer & systemd service
- Clustered mass-update & version control
- Built-in status & health monitoring

</td>
</tr>
</table>

## 📊 Medusa vs. the alternatives

| | **Medusa** | Legacy IPTV panels | Cloud transcoding SaaS |
|---|:---:|:---:|:---:|
| **Hosting** | 🟢 Self-hosted, your servers | 🟢 Self-hosted | 🔴 Vendor cloud |
| **GPU transcoding** | 🟢 NVIDIA · Intel Arc · AMD, built in | 🟡 CPU-only / add-on | 🟢 Yes |
| **Multi-DRM** | 🟢 Widevine · PlayReady · ClearKey | 🔴 Rarely / add-on | 🟡 Extra cost |
| **Watermarking & delogo** | 🟢 Built in | 🔴 No | 🟡 Limited |
| **Clustering & private CDN** | 🟢 Native | 🟡 Manual | 🟢 Provider CDN |
| **Modern control panel** | 🟢 Fast, light & dark themes | 🔴 Dated | 🟡 Varies |
| **Active updates** | 🟢 Signed update feed | 🔴 Often abandoned | 🟢 Managed |
| **Feature access** | 🟢 All features, no limits | 🟡 Tiered / add-ons | 🟡 Metered |
| **Pricing** | 🟢 Flat per-server | 🟡 Per-connection | 🔴 Per-stream / per-GB |
| **Data ownership** | 🟢 100% yours | 🟢 Yours | 🔴 On vendor |

<sub>Comparison is by product category, for general orientation. Capabilities of individual third-party products vary.</sub>

## 👥 Who it's for

- **IPTV / OTT operators** running their own subscriber platform
- **Broadcasters & telcos** needing on-prem transcoding and DRM
- **Resellers** who manage their own sub-accounts, subscriber lines and margins
- **System integrators** building managed streaming for clients

## 🚀 Get started

1. **See it live** — explore the panel and features at **[medusa-engine.com](https://medusa-engine.com)**
2. **Read the docs** — setup, system requirements and guides in the **[Documentation](https://docu.medusa-engine.com)**
3. **Pick a plan** — one licence per server; every feature included, no limits
4. **Deploy** — a single installer command provisions the engine on your Linux server

> 💬 Questions? Reach the team through **[medusa-engine.com](https://medusa-engine.com)**.

## 🏢 About

**Medusa Streaming Engine** is built by **7BYTE Bilişim ve Yazılım** — a software company based in Ankara, Türkiye.

- 🌐 Product: **[medusa-engine.com](https://medusa-engine.com)**
- 📚 Documentation: **[docu.medusa-engine.com](https://docu.medusa-engine.com)**
- 🏷️ Status page: **[medusa-engine.com/status](https://medusa-engine.com/status)**
- 📰 Changelog: **[medusa-engine.com/changelog.php](https://medusa-engine.com/changelog.php)**
- 🧑‍💻 Company: **[7byte.dev](https://7byte.dev)**

<div align="center">
<br>

**[⬆ Back to top](#)** · Made with ⚡ by 7BYTE · © 2026 7BYTE Bilişim ve Yazılım

</div>
