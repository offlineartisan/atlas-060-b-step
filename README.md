# atlas-060-b-step

**Chord steps** · Write conditional chord sequences.

![Atlas 060 Chord steps Scandinavian Portable CLAP editor with Voicing, Length, Swing and Pass controls](docs/screenshot.png)

[More in MIDI and tuning](https://github.com/offlineartisan/gedk-atlas#midi-and-tuning) · [Browse all 150 plugins](https://github.com/offlineartisan/gedk-atlas)

## Background

Built from [surge-synthesizer/b-step](https://github.com/surge-synthesizer/b-step) (MIT / GPL-3.0 (dual)) as a real-time stereo CLAP plugin (Sampler / MIDI / Utility) with an embedded software-rendered Scandinavian Portable UI, ported to pure Rust DSP using [GEDK](https://github.com/offlineartisan/gedk).

Upstream project description — MonoPlugs b-step polyphonic step sequencer

## Download (Linux & macOS CLAP)

Prebuilt CLAP binaries are published on the [Releases](https://github.com/offlineartisan/atlas-060-b-step/releases) page:

- **Linux (`x86_64`)**: `atlas-060-b-step-linux-x86_64.clap.tar.gz` — extract `atlas-060-b-step.clap` to `~/.clap/`
- **macOS (`arm64`)**: `atlas-060-b-step-macos-arm64.clap.tar.gz` — extract `atlas-060-b-step.clap` bundle to `~/Library/Audio/Plug-Ins/CLAP/`

## Editor

The **Scandinavian Portable** panel uses GEDK’s native controls. Drag vertically to adjust a macro, hold Shift for finer changes, scroll to step, or right-click to restore its default.

## Build from Source

Use Rust 1.95+ and the [Atlas build kit](https://github.com/offlineartisan/gedk-atlas/tree/6544bfecb5038a3be0ee7e4e5ea670ba800785c5/build-kit) for the matching GEDK controls, DSP and fonts. From this checkout, run

```bash
git clone --depth 1 https://github.com/offlineartisan/gedk-atlas.git ../gedk-atlas
bash ../gedk-atlas/build-kit/build.sh .
```

The native CLAP file or Apple Silicon bundle is written to `dist/`. Mac builds are ad hoc signed.

## Built With

- **[GEDK](https://github.com/offlineartisan/gedk)** — Rust audio DSP and UI toolkit
- Upstream attribution and third-party notices: [NOTICES.md](./NOTICES.md)
