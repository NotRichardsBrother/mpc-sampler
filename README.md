# MPC Beat-Maker & Sampler

A standalone, mobile-first 16-pad beat maker and sampler that runs entirely in the browser. No installs, no dependencies, no external audio files.

**Live app:** https://notrichardsbrother.github.io/mpc-sampler/

## Features

- **16 MPC pads** in classic 4x4 bottom-up order (Pad 1 bottom-left, Pad 16 top-right), triggered instantly on touch (`pointerdown`) with pad glow and selected-pad highlight.
- **Built-in synthesized drum kit** (Web Audio API): Kick, Snare, Closed Hat, Open Hat (closed hat chokes the open hat), Clap, Rim, Low/Mid/High Toms, Crash, Ride, 808 Sub, Cowbell, Shaker, Chord Stab, FX.
- **Sequencer clock** with lookahead scheduling: Play/Stop, BPM 60-180, Tap Tempo, Swing 0-60%, Metronome.
- **Pattern presets:** Boom Bap, Trap, House, Empty.
- **16-step sequencer** for the selected pad with a live playhead, plus **Live Overdub Record** (REC) that quantizes pad hits to the nearest step while playing.
- **Per-pad sampler:** record from the microphone, load an audio file, Volume, Pitch (-12 to +12 semitones), Start Trim (0-85%), Reset Pad.
- **Installable PWA:** add to your Android home screen from Chrome's menu ("Add to Home screen" / "Install app").

## Files

- `index.html` - the whole app (HTML, CSS, JS inline)
- `manifest.webmanifest` - web app manifest
- `icon.svg`, `icon-192.png`, `icon-512.png` - app icons

## Notes

- Microphone recording requires HTTPS (GitHub Pages provides it) and mic permission.
- Samples live in memory only; reloading the page clears recorded or loaded samples and edited patterns.
