> 🎛️ Part of the [TizWildin Plugin Ecosystem](https://garebear99.github.io/TizWildinEntertainmentHUB/) — 20+ free audio plugins with a live update dashboard.
>
> [FreeEQ8](https://github.com/GareBear99/FreeEQ8) · [ProEQ8](https://github.com/GareBear99/FreeEQ8) · [FreeVox8](https://github.com/GareBear99/FreeVox8) · [XyloCore](https://github.com/GareBear99/XyloCore) · [Instrudio](https://github.com/GareBear99/Instrudio) · [Therum](https://github.com/GareBear99/Therum_JUCE-Plugin) · [BassMaid](https://github.com/GareBear99/BassMaid) · [SpaceMaid](https://github.com/GareBear99/SpaceMaid) · [GlueMaid](https://github.com/GareBear99/GlueMaid) · [MixMaid](https://github.com/GareBear99/MixMaid) · [MultiMaid](https://github.com/GareBear99/MultiMaid) · [MeterMaid](https://github.com/GareBear99/MeterMaid) · [ChainMaid](https://github.com/GareBear99/ChainMaid) · [PaintMask](https://github.com/GareBear99/PaintMask_Free-JUCE-Plugin) · [WURP](https://github.com/GareBear99/WURP_Toxic-Motion-Engine_JUCE) · [AETHER](https://github.com/GareBear99/AETHER_Choir-Atmosphere-Designer) · [WhisperGate](https://github.com/GareBear99/WhisperGate_Free-JUCE-Plugin) · [RiftWave](https://github.com/GareBear99/RiftWaveSuite_RiftSynth_WaveForm_Lite) · [FreeSampler](https://github.com/GareBear99/FreeSampler_v0.3) · [VF-PlexLab](https://github.com/GareBear99/VF-PlexLab) · [PAP-Forge-Audio](https://github.com/GareBear99/PAP-Forge-Audio)
>
> 🎧 **SoundCloud:** [TizWildin on SoundCloud](https://soundcloud.com/tizwildin) — original music, remixes, VIP mixes, experimental drops, and underground releases.
>
> 🎁 [Free Packs & Samples](#tizwildin-free-sample-packs) — jump to free packs & samples
>
> 🚀 **Start Here:** [Awesome Audio Plugins Dev](https://github.com/GareBear99/awesome-audio-plugins-dev) — the best first stop for the GareBear99 / TizWildin audio ecosystem: plugin discovery, JUCE/VST3/AU, DSP, FreeEQ8, FreeVox8, and open audio-dev resources.
>
> 📚 [Awesome Audio Lists](https://github.com/GareBear99/awesome-audio-lists) — parent discovery hub for audio directories, plugin submission targets, sample-pack directories, and platform lists.
>
> 🌎 [Awesome Music Platforms](https://github.com/GareBear99/awesome-music-platforms) — music distribution, beat selling, sample packs, sync licensing, promotion, storefronts, analytics, and independent artist tools.
>
> 🐍 [Awesome Python Audio Science](https://github.com/GareBear99/awesome-python-audio-science) — Python scientific audio, DSP, MIR, datasets, ML audio, notebooks, and plugin-testing research tooling.
>
> ▶️ **[YouTube](https://www.youtube.com/@gfgfvmhj)** — music, visuals, demos, and releases  
> 🌊 **[Voxel Audio](https://github.com/GareBear99/Voxel_Audio)** — free RGB waveform visualizer and audio export tool  
> 📘 **[Facebook Page](https://www.facebook.com/profile.php?id=61564485196765)** — TizWildin / GareBearProductionz updates and Media  
> 🗂️ **[Release Vault](https://ffm.bio/no4km87)** — official monetized releases, distributed tracks, and catalog proof

> 🗂️ **Release Vault Repo:** [https://github.com/GareBear99/TizWildin-Release-Vault](https://github.com/GareBear99/TizWildin-Release-Vault)


## Branching / Release Governance

Work in this repo is organised by branch: site updates, directory submissions, and catalog upkeep each get their own branch so nothing half-finished reaches the live site. Start with [`docs/BRANCHING_STRATEGY.md`](docs/BRANCHING_STRATEGY.md), [`docs/branch-map.json`](docs/branch-map.json), and [`docs/BRANCH_EXECUTION_QUEUE.md`](docs/BRANCH_EXECUTION_QUEUE.md).

Required validation before merging catalog/submission work:

```bash
python scripts/build_public_index.py
python scripts/validate_public_index.py
python scripts/validate_branch_map.py
```

Current recommended branch: `seo/public-index-v8-branching`. Next queued branches: `submission/libhunt-arc-graph`, `submission/libhunt-tizwildin-audio-graph`, `route/github-topics-cleanup`, `route/openhub-sourceforge`, `route/awesome-lists`, `arc/source-spine-index`, and `audio/tizwildin-directory-index`.

## V1 Toggle Default

This build is based on the previous default package. `docs/index.html` remains the default V1 public dashboard, and the auto-check toggle defaults ON for first-time visitors while still respecting manual user choice.

## V1 Lists Tab

The default `.io` public dashboard (`docs/index.html`) includes a **📚 Lists** tab. The first/featured route is now **`awesome-audio-plugins-dev`** as the ecosystem **Start Here** list, followed by `awesome-audio-lists`, `awesome-music-platforms`, `awesome-python-audio-science`, FreeEQ8, FreeVox8, Release Vault, and the TizWildin router surfaces for packs/deconstructed loops. The tab is data-driven by `lists.json` and `docs/data/lists.json` so future list/project anchors can be added without editing layout code.

<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&height=200&color=0:0a0b12,50:1e2754,100:6c7bbd&text=TizWildin%20Entertainment%20HUB&fontSize=36&fontColor=e8eaf0&animation=fadeIn&fontAlignY=36&desc=The%20Free%20Modular%20Audio%20Plugin%20Ecosystem&descSize=16&descColor=a0a6bc&descAlignY=56" width="100%">
</div>

<div align="center">

<a href="https://git.io/typing-svg"><img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=22&duration=4000&pause=1000&color=6C7BBD&center=true&vCenter=true&width=840&lines=21+Plugin+Versions+%2B+The+HUB;Updater+%7C+Version+Controller+%7C+Downloader;Every+plugin+has+a+free+version+on+the+HUB;Payments+and+upgrades+live+inside+each+product" alt="Typing SVG" /></a>

<br>

<a href="https://github.com/GareBear99/TizWildinEntertainmentHUB/tree/main/hub_app"><img src="https://img.shields.io/badge/🛠️_BUILD_DESKTOP_APP_FROM_SOURCE-6c7bbd?style=for-the-badge&logo=github&logoColor=white" alt="Build the desktop app from source" /></a>

> No signed installers yet — the desktop VST3/AU/Standalone app is a buildable JUCE scaffold in `hub_app/` (this repo has no GitHub Releases yet), so there is no installer to download. The live HUB is the web dashboard below; when the first Release ships, this badge will point at its installers.

<br>

<a href="https://garebear99.github.io/TizWildinEntertainmentHUB/"><img src="https://img.shields.io/badge/🌐_OPEN_DASHBOARD-6c7bbd?style=for-the-badge&logoColor=white" alt="Dashboard" /></a>
<a href="https://github.com/GareBear99/TizWildinEntertainmentHUB/fork"><img src="https://img.shields.io/badge/⭐_FORK_&_STAR-1e2754?style=for-the-badge&logo=github&logoColor=white" alt="Fork" /></a>

<br><br>

<img src="https://img.shields.io/badge/Plugins-21-22c55e?style=flat&logo=audacity&logoColor=white" alt="Plugins" />
<img src="https://img.shields.io/github/stars/GareBear99/TizWildinEntertainmentHUB?style=flat&color=eab308&logo=github&logoColor=white&label=Stars" alt="Stars" />
<img src="https://img.shields.io/github/forks/GareBear99/TizWildinEntertainmentHUB?style=flat&color=6c7bbd&logo=github&logoColor=white&label=Forks" alt="Forks" />
<img src="https://img.shields.io/github/last-commit/GareBear99/TizWildinEntertainmentHUB?style=flat&color=a78bfa&logo=git&logoColor=white&label=Last%20Commit" alt="Last Commit" />
<img src="https://img.shields.io/badge/License-Free-4ade80?style=flat&logo=creative-commons&logoColor=white" alt="License" />

</div>

<p align="center"><img src="https://i.imgur.com/dBaSKWF.gif" height="40" width="100%"></p>

## 🔐 Built on ARC-Core

> The HUB's authority, entitlement, and release-polling backbone is **[ARC-Core](https://github.com/GareBear99/ARC-Core)** — the deterministic event / receipt / authority kernel used across the whole ARC ecosystem.

| HUB capability | ARC-Core pattern |
|---|---|
| Plugin entitlements & license state | Signed receipts — every activation/deactivation is an event, not a mutable row |
| Seat assignment + transfer | Authority-gated mutations with full audit trail |
| Stripe billing reconciliation | Webhook events ingested into the ARC-Core event chain; disputes resolved by replay |
| GitHub release polling | New releases are events; update-eligibility derived by replaying release chain vs entitlement chain |
| Activation check (machine fingerprint + session) | ARC-Core's authority primitive applied to plugin activation |
| Support tickets | Case-management pattern (events attached to the case) |
| Version controller (local vs release) | Event-sourced diff against the canonical release log |

Because the HUB inherits ARC-Core's discipline, every entitlement, activation, update, and billing transaction is **replayable**, **tamper-evident**, and **SHA-256 addressable**.

Related ARC repos:

- [ARC-Core](https://github.com/GareBear99/ARC-Core) — authority / event / receipt kernel *(backbone of this HUB)*
- [Arc-RAR](https://github.com/GareBear99/Arc-RAR) — archive / rollback bundles (future: per-plugin entitlement snapshots)
- [ARC-Neuron-LLMBuilder](https://github.com/GareBear99/ARC-Neuron-LLMBuilder) — governed AI build loop (same author, same doctrine)

<p align="center"><img src="https://i.imgur.com/dBaSKWF.gif" height="40" width="100%"></p>

## 🚀 What This Is

The HUB is its own **TizWildinEntertainment product** — a **VST3/AU plugin + Standalone app** that lives right inside your DAW (Ableton, Logic, Reaper, etc.) or runs on its own:

- **🎛️ In-DAW Plugin (VST3/AU)** — load the HUB inside your DAW like any other plugin to browse, install, and update every free TizWildin plugin without leaving your session
- **🖥️ Standalone App** — also runs as a standalone desktop app on macOS, Windows, and Linux
- **🌐 Web Dashboard** — browse every plugin, check versions, grab free builds, or jump straight to source
- **🔄 Version Controller** — compare local plugin versions against GitHub releases
- **⬇️ One-Click Install / Install All** — download and install individual plugins or hit "Install All" to grab the whole ecosystem
- **🔁 Auto-Update Toggle** — opt into automatic update checks on launch
- **🆓 Free-version-first delivery** — every plugin on the HUB has a free version
- **💳 Payments stay in the plugin** — optional upgrades, unlocks, or purchases happen inside each product instead of inside the HUB

> Available now as the [live web dashboard](https://garebear99.github.io/TizWildinEntertainmentHUB/). The desktop VST3/AU/Standalone app is a [buildable JUCE scaffold](https://github.com/GareBear99/TizWildinEntertainmentHUB/tree/main/hub_app) — no signed installers or GitHub Release yet.

<p align="center"><img src="https://i.imgur.com/dBaSKWF.gif" height="40" width="100%"></p>

## 🥇 Flagship

| Plugin | Description | Status |
|--------|-------------|--------|
| [**FreeEQ8**](https://github.com/GareBear99/FreeEQ8) | 8-band parametric EQ — dynamic EQ, linear phase, match EQ, M/S, spectrum analyzer | ✅ Production |
| [**ProEQ8**](https://github.com/GareBear99/FreeEQ8) | Commercial 24-band parametric EQ — the pro companion to FreeEQ8. Checkout coming soon. | ⚠️ Beta |
| [**FreeVox8**](https://github.com/GareBear99/FreeVox8) | Spectral vocoder, ghost-resynthesis, and dynamic masking plugin | ⚠️ Beta |

## 🎹 Instruments

| Plugin | Description | Status |
|--------|-------------|--------|
| [**Instrudio**](https://github.com/GareBear99/Instrudio) | 10 fully playable instruments — cross-platform instrument ecosystem | ⚠️ Beta |
| [**XyloCore**](https://github.com/GareBear99/XyloCore) | Playable xylophone / tuned-percussion instrument with velocity-mapped samples | ⚠️ Beta |
| [**Therum**](https://github.com/GareBear99/Therum_JUCE-Plugin) | Free wavetable synthesizer — v1.0.0 alpha, macOS/Windows/Linux, [DOWNLOAD NOW](https://github.com/GareBear99/Therum_JUCE-Plugin/releases/tag/v1.0.0) | ⚠️ Alpha |

## 🧹 Maid Suite

| Plugin | Description | Status |
|--------|-------------|--------|
| [**BassMaid**](https://github.com/GareBear99/BassMaid) | Bass enhancement and low-end processing — in development (~25%), nothing published | 🚧 Dev |
| [**SpaceMaid**](https://github.com/GareBear99/SpaceMaid) | Spatial reverb — v1.0.2-alpha macOS-only, [$0-or-donate on itch](https://garebearproductionz.itch.io/spacemaid), [website](https://garebear99.github.io/SpaceMaid/) | ⚠️ Alpha |
| [**GlueMaid Lite**](https://garebearproductionz.itch.io/gluemaid-lite) | Mix bus glue and cohesion — 1.0.0 Alpha, all platforms (AU macOS only), free | ⚠️ Alpha |
| [**MixMaid**](https://github.com/GareBear99/MixMaid) | Spectral balance and mix correction | ✅ Production |
| [**MultiMaid**](https://github.com/GareBear99/MultiMaid) | Focused multiband dynamics, non-overlapping with the rest of the Maid suite | ⚠️ Beta |
| [**MeterMaid**](https://github.com/GareBear99/MeterMaid) | ITU-R BS.1770-4 / EBU R128 mastering & metering suite with an octagonal target radar | ⚠️ Beta |
| [**ChainMaid**](https://github.com/GareBear99/ChainMaid) | Chain utility + sidechain engine — prototype only, nothing published; Coming Soon in the MasterMaid chain | 🚧 Dev |

## 🔊 Sound Design

| Plugin | Description | Status |
|--------|-------------|--------|
| [**RiftWave Suite**](https://github.com/GareBear99/RiftWaveSuite_RiftSynth_WaveForm_Lite) | Modular synth + waveform synthesis — [▶️ Play RiftAscent demo](https://garebear99.github.io/RiftAscent/) | ⚠️ Beta |

## 🧪 Experimental

| Plugin | Description | Status |
|--------|-------------|--------|
| [**PaintMask**](https://github.com/GareBear99/PaintMask_Free-JUCE-Plugin) | Visual paint-based audio processing — brush strokes become MIDI patterns | ⚠️ Beta |
| [**WURP**](https://github.com/GareBear99/WURP_Toxic-Motion-Engine_JUCE) | Toxic Motion Engine — formant motion, corrosive saturation, elastic pitch | ✅ Production |
| [**AETHER**](https://github.com/GareBear99/AETHER_Choir-Atmosphere-Designer) | Choir & atmosphere designer — procedural choirs, pads, evolving textures | ⚠️ Beta |
| [**WhisperGate**](https://github.com/GareBear99/WhisperGate_Free-JUCE-Plugin) | Procedural whispers and ritual atmospheres via interactive geometry | ✅ Production |
| [**FreeSampler**](https://github.com/GareBear99/FreeSampler_v0.3) | Lightweight audio sampler plugin | 🚧 Dev |
| [**VF-PlexLab**](https://github.com/GareBear99/VF-PlexLab) | VocalForge PersonaPlex Lab — JUCE plugin + backend + HTML tester for voice-conditioned vocal asset generation | 🚧 Dev |
| [**PAP-Forge-Audio**](https://github.com/GareBear99/PAP-Forge-Audio) | Procedural Autonomous Plugins runtime for generating and validating plugin projects from natural-language sound intent | 🚧 Dev |

## 🔧 Tools

| Tool | Description | Status |
|------|-------------|--------|
| [**ARC-AudioBench**](https://github.com/GareBear99/ARC-AudioBench) | Open-source audio tool benchmarking software — measure and compare DSP performance | ✅ Production |
| [**Voxel Audio**](https://github.com/GareBear99/Voxel_Audio) | Free RGB waveform visualizer and audio export tool | ✅ Production |
| [**BannerBass**](https://github.com/GareBear99/BannerBass) | No-server static banner maker for music release artwork | ✅ Production |
| [**Gatorrent**](https://garebear99.github.io/Gatorrent/) | Torrent client — v1.0.1 Alpha Intel macOS DMG, [DOWNLOAD NOW](https://github.com/GareBear99/Gatorrent/releases/download/v1.0.1-alpha/Gatorrent-V1.0.1-Alpha-macOS-Intel.dmg) | ⚠️ Alpha |
| [**Instrudio Violin**](https://garebear99.github.io/Instrudio/Instrudio_v2/violin.html) | Browser-playable MIDI violin from the Instrudio suite | ✅ Production |
| [**Instrudio Bongo**](https://garebear99.github.io/Instrudio/Instrudio_v2/bongo.html) | Browser-playable MIDI bongo percussion | ✅ Production |
| [**Instrudio Harp**](https://garebear99.github.io/Instrudio/Instrudio_v2/harp.html) | Browser-playable MIDI harp | ✅ Production |
| [**SlushAI**](https://garebear99.github.io/SlushAI/) | Image-to-3D modeller (AI3DModeller) using TripoSR — public repo/site, in development | 🚧 Dev |

## 🎮 Games

| Game | Description | Status |
|------|-------------|--------|
| [**RiftAscent**](https://garebear99.github.io/RiftAscent/) | Canvas-based action game with prestige cycles and procedural audio — backed by the RiftWave Suite synth engine | ⚠️ Alpha |
| [**Neolution**](https://garebear99.github.io/Neolution/) | CPU-light Canvas2D rhythm game with 8 lanes, gamepad support, and real-time audio analysis | ⚠️ Alpha |
| **WraithEternal** | Dark action game (coming soon) | 🚧 Planned |
| **SlimeVeil** | Stylized slime-horror game (coming soon) | 🚧 Planned |
| **ThingsHappening** | Experimental game (coming soon) | 🚧 Planned |
| **M.O.M** | Game (coming soon) | 🚧 Planned |

## 📄 Academics & Papers

### 🎧 Audio DSP

| Title | Venue | Status |
|-------|-------|--------|
| [**Real-Time State-Space Parameterization and Lock-Free Semantic Analysis in Digital Equalization**](https://github.com/GareBear99/FreeEQ8/blob/main/PAPER.md) | DAFx / AES target | 📝 Preprint |
| [**Therum: A Serum-2-Quality Hybrid Synthesizer in Framework-Free C++**](https://github.com/GareBear99/Therum_JUCE-Plugin/blob/main/PAPER.md) | Preprint | 📝 Preprint |
| [**FreeEQ8 Technical Architecture**](https://dev.to/tizwildin/real-time-state-space-parameterization-and-lock-free-semantic-analysis-in-digital-equalization-38jn) | dev.to | ✅ Published |
| [**FreeEQ8 Current Status: Rekkerd Coverage & Road to Smart EQ**](https://dev.to/tizwildin/freeeq8-current-status-open-source-parametric-eq-rekkerd-coverage-and-the-road-to-smart-eq-3pk6) | dev.to | ✅ Published |
| [**Studio Violin: Helmholtz Bowed String, H2 Correction, Stradivari Body EQ & Sympathetic Resonance**](https://dev.to/tizwildin/studio-violin-helmholtz-bowed-string-h2-correction-stradivari-body-eq-sympathetic-resonance-3c8l) | dev.to | ✅ Published |
| [**Made This for Developers & Producers Alike**](https://dev.to/tizwildin/made-this-for-developers-producers-alike-30bo) | dev.to | ✅ Published |
| [**Lock-Free Dynamic EQ Architecture: A Production-Grade SVF Implementation in JUCE/C++ (DAFx26 Paper)**](https://dev.to/tizwildin/lock-free-dynamic-eq-architecture-a-production-grade-svf-implementation-in-jucec-n52) | dev.to | ✅ Published |

### 🤖 AI / ARC Ecosystem

| Title | Venue | Status |
|-------|-------|--------|
| [**ARC-Neuron LLMBuilder and the Future Economics of Real AI**](https://dev.to/tizwildin/arc-neuron-llmbuilder-and-the-future-economics-of-real-ai-3j4) | dev.to | ✅ Published |
| [**Proto-Synth Grid Engine: Building a Math-First 2D World Runtime That Feels 3D**](https://dev.to/tizwildin/proto-synth-grid-engine-building-a-math-first-2d-world-runtime-that-feels-3d-4j17) | dev.to | ✅ Published |

<p align="center"><img src="https://i.imgur.com/dBaSKWF.gif" height="40" width="100%"></p>

<div align="center">

### ⚡ Plugin Feature Matrix

</div>

| Feature | FreeEQ8 | FreeVox8 | Instrudio | XyloCore | Maid Suite | PaintMask | WURP | AETHER | WhisperGate | Therum | RiftWave | FreeSampler |
|---------|---------|----------|-----------|----------|------------|-----------|------|--------|-------------|--------|----------|-------------|
| VST3 | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| AU | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Standalone | ✅ | ❌ | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| Free | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Open Source | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| In HUB Dashboard | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| GitHub Release | ✅ | 🔜 | 🔜 | 🔜 | 🔜 | 🔜 | 🔜 | 🔜 | 🔜 | 🔜 | 🔜 | 🔜 |

<p align="center"><img src="https://i.imgur.com/dBaSKWF.gif" height="40" width="100%"></p>

## 🌐 Live Dashboard

<div align="center">

<a href="https://garebear99.github.io/TizWildinEntertainmentHUB/"><img src="https://img.shields.io/badge/🌐_OPEN_LIVE_DASHBOARD-22c55e?style=for-the-badge" alt="Dashboard" /></a>

</div>

The dashboard at **[garebear99.github.io/TizWildinEntertainmentHUB](https://garebear99.github.io/TizWildinEntertainmentHUB/)** provides:

- 🟢 **Green** — latest version, up to date
- 🟡 **Yellow "NEW RELEASE"** — released in the last 7 days
- 🟣 **Purple "FREE SOURCE READY"** — no packaged release yet, but the free source/repo is ready
- ⬇️ **Download buttons** — direct links to free releases or source repos
- 🔁 **Auto-check toggle** — remembered across visits

> Reads from [`plugins.json`](plugins.json) · Fetches from GitHub API (unauthenticated, 60 req/hr)

<p align="center"><img src="https://i.imgur.com/dBaSKWF.gif" height="40" width="100%"></p>

<details>
<summary>📁 REPOSITORY STRUCTURE</summary>

```
TizWildinEntertainmentHUB/
├── docs/                    # GitHub Pages public site
│   ├── index.html           # Web dashboard
│   ├── pages/               # One page per plugin, pack, and game
│   ├── assets/social/       # Generated social-card SVGs
│   ├── public-index.json    # Catalog data behind the site
│   ├── search-index.json    # Full-text search index
│   ├── sitemap.xml          # Site map
│   └── source-repos.json    # Source repository list
├── plugins.json             # Plugin catalog
├── packs.json               # Sample pack manifest
├── lists.json               # Awesome-list / discovery manifest
├── tools.json               # Tools & MIDI instruments manifest
├── games.json               # Games manifest
├── academics.json           # Papers & articles manifest
├── promotionals.json        # Social / music / community links
├── hub_app/                 # JUCE plugin (VST3/AU/Standalone)
│   ├── Source/
│   └── CMakeLists.txt
├── arc_service/             # FastAPI backend (ARC authority layer)
│   ├── app/api/routes.py
│   ├── app/services/        # Auth, billing, entitlements, etc.
│   └── requirements.txt
├── scripts/                 # Index builders, validators, sync
├── schemas/                 # JSON schemas
├── stripe/                  # Stripe billing config
└── .github/workflows/       # CI/CD
```

</details>

<details>
<summary>⚡ QUICK START</summary>

### Use the Dashboard (recommended)
Visit **[garebear99.github.io/TizWildinEntertainmentHUB](https://garebear99.github.io/TizWildinEntertainmentHUB/)** → click "Check All Updates" → download the free version or jump to source.


### Keeping the catalog in sync

The catalog is driven by the data files at the repo root. Add a project to any of them (`plugins.json`, `packs.json`, `lists.json`, `tools.json`, `games.json`, `academics.json`, `promotionals.json`), then run `python scripts/sync_source_spine_from_manifests.py` before rebuilding the site catalog. See [`docs/SOURCE_SPINE_AUTOSYNC.md`](docs/SOURCE_SPINE_AUTOSYNC.md).

### Add a Plugin
Edit `plugins.json` and add an entry:
```json
{
  "id": "myplugin",
  "name": "MyPlugin",
  "description": "What it does.",
  "category": "flagship",
  "repo": "MyPlugin-Repo-Name",
  "license": "FREE",
  "formats": ["VST3", "AU"],
  "status": "production"
}
```
The dashboard automatically picks it up and checks for releases.

</details>

<details>
<summary>🛣️ ROADMAP</summary>

- [x] HUB plugin (VST3/AU/Standalone) with in-DAW install, update, and version checking
- [x] CI/CD build pipeline for HUB (macOS/Windows/Linux)
- [x] Web dashboard with live GitHub release checking
- [ ] SoundCloud OAuth login + follow-gated free pack downloads
- [ ] 24/7 YouTube radio stream with song-submission routing
- [ ] 🎁 1,000 user giveaway — free plugin upgrades, exclusive sample packs, and more
- [ ] Create packaged releases for every plugin so the HUB can offer binaries before source
- [ ] Add CI/CD build pipelines per individual plugin
- [ ] Plugin preset sharing via the HUB
- [ ] Audio demos and before/after comparisons
- [ ] Preset packs per plugin

</details>

<p align="center"><img src="https://i.imgur.com/dBaSKWF.gif" height="40" width="100%"></p>

<p align="center"><img src="https://i.imgur.com/dBaSKWF.gif" height="40" width="100%"></p>

<div align="center">

Explore the full plugin and resource list: [**Awesome Audio Plugins & Dev**](https://github.com/GareBear99/awesome-audio-plugins-dev)

<p align="center"><img src="https://i.imgur.com/dBaSKWF.gif" height="40" width="100%"></p>

### 💫 Thanks to our supporters

<a href="https://github.com/GareBear99/TizWildinEntertainmentHUB">
  <img src="https://img.shields.io/github/stars/GareBear99/TizWildinEntertainmentHUB?style=flat&color=eab308&logo=github&logoColor=white&label=Stars" alt="Stargazers" />
</a>

<a href="https://github.com/GareBear99/TizWildinEntertainmentHUB/network/members">
  <img src="http://reporoster.com/forks/dark/GareBear99/TizWildinEntertainmentHUB" alt="Forkers" />
</a>

</div>

<p align="center"><img src="https://i.imgur.com/dBaSKWF.gif" height="40" width="100%"></p>

<div align="center">

### 🔗 More from TizWildin

<a href="https://github.com/GareBear99/awesome-audio-plugins-dev"><img src="https://img.shields.io/badge/Awesome_Audio_Plugins-200%2B_Free_Tools-6c7bbd?style=for-the-badge&logo=github&logoColor=white" alt="Awesome List" /></a>

<br><br>

```diff
+ Project Status: Active
! Delivery Model: Free versions first · upgrades in product
# Formats: VST3, AU, Standalone
```

<br>

Built with ❤️ by **Gary Doman** (GareBear99 / TizWildin)

*"Great sound shouldn't cost anything."*

</div>

<img src="https://capsule-render.vercel.app/api?type=waving&height=120&color=0:0a0b12,50:1e2754,100:6c7bbd&section=footer" width="100%">

## TizWildin FREE sample packs

| Pack | Description |
|------|-------------|
| [**TizWildin-Aurora**](https://github.com/GareBear99/TizWildin-Aurora) | 3-segment original synth melody pack with loops, stems, demo renders, and neon/cinematic phrasing |
| [**TizWildin-Obsidian**](https://github.com/GareBear99/TizWildin-Obsidian) | Dark cinematic sample pack with choir textures, menu loops, transitions, bass, atmosphere, drums, and electric-banjo extensions |
| [**TizWildin-Skyline**](https://github.com/GareBear99/TizWildin-Skyline) | 30 BPM-tagged synthwave and darkwave loops with generator snapshot and dark neon additions |
| [**TizWildin-Chroma**](https://github.com/GareBear99/TizWildin-Chroma) | Multi-segment game synthwave loop sample pack from TizWildin Entertainment |
| [**TizWildin-Chime**](https://github.com/GareBear99/TizWildin-Chime) | Multi-part 88 BPM chime collection spanning glass, void, halo, reed, and neon synthwave lanes |
| [**Free Violin Synth Sample Kit**](https://github.com/GareBear99/Free-Violin-Synth-Sample-Kit) | Physical-model violin sample kit rendered from the Instrudio violin instrument |
| [**Free Dark Piano Sound Kit**](https://github.com/GareBear99/Free-Dark-Piano-Sound-Kit) | 88 piano notes + dark/cinematic loops and MIDI |
| [**Free 808 Producer Kit**](https://github.com/GareBear99/Free-808-Producer-Kit) | 94 hand-crafted 808 bass samples tuned to every chromatic key |
| [**Free Riser Producer Kit**](https://github.com/GareBear99/Free-Riser-Producer-Kit) | 115+ risers and 63 downlifters - noise, synth, drum, FX, cinematic |
| [**Phonk Producer Toolkit**](https://github.com/GareBear99/Phonk_Producer_Toolkit) | Drift phonk starter kit - 808s, cowbells, drums, MIDI, templates |
| [**Free Future Bass Producer Kit**](https://github.com/GareBear99/Free-Future-Bass-Producer-Kit) | Loops, fills, drums, bass, synths, pads, and FX |

### Related audio projects
- [**VF-PlexLab**](https://github.com/GareBear99/VF-PlexLab) - VocalForge PersonaPlex Lab starter repo for a JUCE plugin + local backend + HTML tester around NVIDIA PersonaPlex.
- [**PAP-Forge-Audio**](https://github.com/GareBear99/PAP-Forge-Audio) - Procedural Autonomous Plugins runtime for generating, branching, validating, and restoring plugin projects from natural-language sound intent.


## V1 Stable Release Checks

The V1 public dashboard now avoids red failure cards when GitHub's release API is throttled, offline, or temporarily unavailable. It falls back to `FREE SOURCE READY` and keeps the repo/source buttons usable.


## Public Page Routing

- `docs/index.html` — the homepage visitors land on
- `docs/index-seo.html` — an older catalog landing page, kept out of search results
- The header and footer link to About, Contact, and the Privacy Policy (`docs/pages/about.html`, `docs/pages/contact.html`, `docs/pages/privacy-policy.html`)

GitHub Pages setting:

```text
Settings → Pages → Deploy from branch → main → /docs
```

## How the site catalog works

The homepage (`docs/index.html`) is the front door. Behind it, every plugin, pack, game, and list also gets its own page under `docs/pages/`, generated from the catalog data files so the site stays in sync with what actually exists.

Key files:

- `docs/ecosystem-index.html` — one long page listing everything (kept out of search results; the homepage is the page meant for visitors).
- `docs/arc-index.html` — the same kind of listing for the ARC projects (also kept out of search results).
- `docs/public-index.json` — the catalog data the site is built from.
- `docs/llms.txt` — a plain-text version of the catalog.
- `docs/PUBLIC_LINK_GRAPH.md` — a readable map of how the pages link together.
- `docs/sitemap.xml` and `docs/robots.txt` — the standard site-map files.

Regenerate the catalog after editing any data file (`plugins.json`, `packs.json`, `lists.json`, `tools.json`, `games.json`, `academics.json`, `promotionals.json`):

```bash
python3 scripts/build_public_index.py
```

Every project in the catalog gets a real page of its own, so links keep working even with JavaScript turned off.

## Checking the catalog

The generated pages are checked before they ship, so broken links and missing pages get caught here instead of by visitors.

Regenerate and validate it with:

```bash
python scripts/build_public_index.py
python scripts/validate_public_index.py
```

Generated public outputs include:

- `docs/ecosystem-index.html`
- `docs/arc-index.html`
- `docs/pages/*.html`
- `docs/public-index.json`
- `docs/llms.txt`
- `docs/sitemap.xml`
- `docs/PUBLIC_LINK_GRAPH.md`
- `docs/assets/social/*.svg`
- `docs/SEO_BUILD_REPORT.json`

The GitHub Actions workflow at `.github/workflows/public-index.yml` rebuilds and validates the index on push and pull request.

See `docs/PUBLIC_INDEX_READINESS_REPORT.md` for the readiness report.


## Source repository catalog

Add a repository to `docs/source-repos.json`, run `python scripts/build_source_repo_index.py`, and the Hub generates a page for that repo plus a file-search page at `docs/repo-file-search.html` (kept out of search results — it is a tool, not a landing page).

Validation and benchmarking:

```bash
python scripts/build_public_index.py
python scripts/validate_public_index.py
python scripts/build_source_repo_index.py
python scripts/validate_source_index.py
python scripts/benchmark_public_index.py
```

See `docs/SOURCE_INDEXING_SYSTEM.md` and `docs/PUBLIC_INDEX_READINESS_REPORT.md`.

## Link catalog

The Hub can also build a searchable catalog of its own pages and links. Add one repository entry to `docs/source-repos.json`, then run:

```bash
python scripts/build_public_index.py
python scripts/build_source_repo_index.py
python scripts/validate_public_index.py
python scripts/validate_source_index.py
python scripts/benchmark_public_index.py
```

Generated output includes `docs/source-index.json`, `docs/source-link-index.json`, `docs/repo-file-search.html`, per-repository pages, site-map entries, and `llms.txt` entries. Remote GitHub hydration is available with `SOURCE_INDEX_FETCH_REMOTE=1`.



## Search and site-health pages

These are upkeep tools for the site itself, so they are kept out of search results:

- `docs/search.html` — search across the site's pages and links.
- `docs/index-health.html` — a health check for the catalog.
- `docs/repo-readiness.html` — readiness scoring for the listed repositories.
- `docs/search-index.json` — the data file behind site search.
- `docs/index-health.json` — the data file behind the health check.
- `docs/REPOSITORY_READINESS_REPORT.json` — per-repo public submission readiness report.
- `docs/LINK_CHECK_REPORT.json` — offline-safe or live external link check report.

Standard rebuild:

```bash
python scripts/build_public_index.py
python scripts/build_source_repo_index.py
python scripts/build_search_index.py
python scripts/check_public_links.py
python scripts/score_repository_readiness.py
python scripts/build_index_health.py
python scripts/validate_public_index.py
python scripts/validate_source_index.py
python scripts/benchmark_public_index.py
```

## The homepage

The top of `docs/index.html` speaks to visitors first: what they can download, play, and hear. Below that sit the live plugin catalog, free-version downloads, update checks, resource lists, sample packs, games, and music.

See `docs/HUB_TRUST_SPINE.md` for the positioning notes behind that wording.

## AdSense / ads.txt

- Publisher ID (confirmed live in the AdSense account, 2026-11-03): `pub-5584590642779290` — see `docs/ads.txt` (`google.com, pub-5584590642779290, DIRECT, f08c47fec0942fa0`).
- Auto ads is ON for `garebear99.github.io`; the AdSense code is pub-ID-only. **Zero ad units exist in the account, so no slot IDs exist anywhere — none are invented here, and the HUB needs none.**
- No AdSense code is live on the HUB yet, so no ads are served here. The privacy policy (`docs/pages/privacy-policy.html`) discloses the future advertising-cookie behaviour.
- About, Contact, and Privacy are linked from the homepage header and footer: [About](https://garebear99.github.io/TizWildinEntertainmentHUB/pages/about.html) · [Contact](https://garebear99.github.io/TizWildinEntertainmentHUB/pages/contact.html) · [Privacy Policy](https://garebear99.github.io/TizWildinEntertainmentHUB/pages/privacy-policy.html).
- **Domain-root limitation:** AdSense only checks `ads.txt` at the domain root (`garebear99.github.io/ads.txt`). The HUB's own `docs/ads.txt` (served at `/TizWildinEntertainmentHUB/ads.txt`) declares the seller relationship but does NOT clear AdSense's "ads.txt: Not found" for the site — the root `ads.txt` ships with the separate `garebear99.github.io` root-site package (`root-site/` in the ADMENSION work).
