# atlas-035-vst

**Weather seed** · Generate wind resonances and pitched droplets.

![Atlas 035 Weather seed CLAP editor with Rain, Wind, Gust and Drops controls](docs/screenshot.png)

[More in Wavetables and textures](https://github.com/offlineartisan/gedk-atlas#wavetables-and-textures) · [Browse all 150 plugins](https://github.com/offlineartisan/gedk-atlas)

## Background

Built from [vroomai/vst](https://github.com/vroomai/vst) (Apache-2.0) as a real-time stereo CLAP plugin (Instrument / Synth) with an embedded software-rendered Arcade Phosphor UI, ported to pure Rust DSP using [GEDK](https://github.com/offlineartisan/gedk).

Upstream project description — Text-to-audio sound generator plugin via Gradio

## Download (Linux & macOS CLAP)

Prebuilt CLAP binaries are published on the [Releases](https://github.com/offlineartisan/atlas-035-vst/releases) page:

- **Linux (`x86_64`)**: `atlas-035-vst-linux-x86_64.clap.tar.gz` — extract `atlas-035-vst.clap` to `~/.clap/`
- **macOS (`arm64`)**: `atlas-035-vst-macos-arm64.clap.tar.gz` — extract `atlas-035-vst.clap` bundle to `~/Library/Audio/Plug-Ins/CLAP/`

## Build from Source

Requires Rust (edition 2024) and [GEDK](https://github.com/offlineartisan/gedk):

```bash
ATLAS_DEVICE_ID=35 cargo build --release --no-default-features --features clap
```

On Linux, copy `target/release/libatlas_035_vst.so` to `atlas-035-vst.clap`.
On macOS, package `target/release/libatlas_035_vst.dylib` into `atlas-035-vst.clap/Contents/MacOS/atlas-035-vst`.

## Built With

- **[GEDK](https://github.com/offlineartisan/gedk)** — Rust audio DSP and UI toolkit
- Upstream attribution and third-party notices: [NOTICES.md](./NOTICES.md)
