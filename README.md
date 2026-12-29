# atlas-105-caecilia

**Living pipes** · Blend organ stops and draw their harmonics.

![Atlas 105 Living pipes CLAP editor with Foot, Flute, Mixture and Tremulant controls](docs/screenshot.png)

[More in Keys and strings](https://github.com/offlineartisan/gedk-atlas#keys-and-strings) · [Browse all 150 plugins](https://github.com/offlineartisan/gedk-atlas)

## Background

Built from [alessonqueirozdev-hub/Caecilia](https://github.com/alessonqueirozdev-hub/Caecilia) (Apache-2.0) as a real-time stereo CLAP plugin (Instrument / Synth) with an embedded software-rendered Arcade Phosphor UI, ported to pure Rust DSP using [GEDK](https://github.com/offlineartisan/gedk).

Upstream project description — Rust pipe organ with per-rank additive voices and 'living wind' pressure/tremulant modeling

## Download (Linux & macOS CLAP)

Prebuilt CLAP binaries are published on the [Releases](https://github.com/offlineartisan/atlas-105-caecilia/releases) page:

- **Linux (`x86_64`)**: `atlas-105-caecilia-linux-x86_64.clap.tar.gz` — extract `atlas-105-caecilia.clap` to `~/.clap/`
- **macOS (`arm64`)**: `atlas-105-caecilia-macos-arm64.clap.tar.gz` — extract `atlas-105-caecilia.clap` bundle to `~/Library/Audio/Plug-Ins/CLAP/`

## Build from Source

Requires Rust (edition 2024) and [GEDK](https://github.com/offlineartisan/gedk):

```bash
ATLAS_DEVICE_ID=105 cargo build --release --no-default-features --features clap
```

On Linux, copy `target/release/libatlas_105_caecilia.so` to `atlas-105-caecilia.clap`.
On macOS, package `target/release/libatlas_105_caecilia.dylib` into `atlas-105-caecilia.clap/Contents/MacOS/atlas-105-caecilia`.

## Built With

- **[GEDK](https://github.com/offlineartisan/gedk)** — Rust audio DSP and UI toolkit
- Upstream attribution and third-party notices: [NOTICES.md](./NOTICES.md)
