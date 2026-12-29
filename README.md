# atlas-060-b-step

**Chord steps** · Write conditional chord sequences.

![Atlas 060 Chord steps CLAP editor with Voicing, Length, Swing and Pass controls](docs/screenshot.png)

[More in MIDI and tuning](https://github.com/offlineartisan/gedk-atlas#midi-and-tuning) · [Browse all 150 plugins](https://github.com/offlineartisan/gedk-atlas)

## Background

Built from [surge-synthesizer/b-step](https://github.com/surge-synthesizer/b-step) (MIT / GPL-3.0 (dual)) as a real-time stereo CLAP plugin (Sampler / MIDI / Utility) with an embedded software-rendered Arcade Phosphor UI, ported to pure Rust DSP using [GEDK](https://github.com/offlineartisan/gedk).

Upstream project description — MonoPlugs b-step polyphonic step sequencer

## Download (Linux & macOS CLAP)

Prebuilt CLAP binaries are published on the [Releases](https://github.com/offlineartisan/atlas-060-b-step/releases) page:

- **Linux (`x86_64`)**: `atlas-060-b-step-linux-x86_64.clap.tar.gz` — extract `atlas-060-b-step.clap` to `~/.clap/`
- **macOS (`arm64`)**: `atlas-060-b-step-macos-arm64.clap.tar.gz` — extract `atlas-060-b-step.clap` bundle to `~/Library/Audio/Plug-Ins/CLAP/`

## Build from Source

Requires Rust (edition 2024) and [GEDK](https://github.com/offlineartisan/gedk):

```bash
ATLAS_DEVICE_ID=60 cargo build --release --no-default-features --features clap
```

On Linux, copy `target/release/libatlas_060_b_step.so` to `atlas-060-b-step.clap`.
On macOS, package `target/release/libatlas_060_b_step.dylib` into `atlas-060-b-step.clap/Contents/MacOS/atlas-060-b-step`.

## Built With

- **[GEDK](https://github.com/offlineartisan/gedk)** — Rust audio DSP and UI toolkit
- Upstream attribution and third-party notices: [NOTICES.md](./NOTICES.md)
