# MPC-2026 Studio Rack - Beat-Maker & Sampler

A standalone, mobile-first beat maker and sampler that runs entirely in the browser. No installs, no dependencies, no external audio files. All sounds are synthesized or rendered in the browser, so everything is royalty-free.

**Live app:** https://notrichardsbrother.github.io/mpc-sampler/

## Studio rack home screen

The app opens on a vertical studio hardware rack with metal rails and mounting screws. Tap any unit (or its ZOOM IN button) to zoom into it, and use **BACK TO RACK** to return. A master transport bar (Play, Rec, Stop, BPM) stays visible in every view, so the beat keeps playing while you move between modules.

1. **MPC-2026 Sampler** - brushed aluminum faceplate, backlit green LCD (transport state, BPM, swing, preset, selected pad and its source, step and waveform indicator), big PLAY (green LED) and REC (red LED, live overdub) buttons, Stop, Metronome, Tempo 60-180, Tap Tempo, Swing 0-60%, Master volume, Boom Bap / Trap / House / Empty presets, 16 matte rubber pads in classic bottom-up order, and a 16-step sequencer for the selected pad.
2. **Soul Crate Samples** - 12 original soul chops rendered with OfflineAudioContext:
   - Chipmunk Soul: Sunday Choir Chop, Chi-Town Soul Stab, High-Pitch Vocal Flip, Gold Brass Hit
   - Dusty Detroit Neo-Soul: Donuts Rhodes 9th, Detroit Dusty Loop, Slum Vibe Wurli, Late Night Soul Hum
   - Dusty Jazz-Soul: Lootpack Jazz Flute, Beat Konducta Horn, Crate Upright Pluck, Oxnard Psych Chord

   Each chop has an audition button and a LOAD button that puts it on the selected pad. "Load Soul Kit" fills pads 13-16.
3. **FX & Grit Rack** - live master effects: **Vinyl LP** (warmth, rolled-off highs, crackle, 0-100%), **El-P / Killer Mike Grit** (RTJ-style overdrive, hard bus compression and sub punch, 0-100%), Low-Pass Filter, Lo-Fi Bitcrush, Dub Delay/Echo with feedback, and Vinyl Crackle. Plus 8 digital sound effects (Laser Zap, Vinyl Scratch, Tape Stop, Sub Drop, Airhorn, Cyber Riser, 8-Bit Glitch, Dub Siren) that you can play live or assign to any pad.
4. **Mic & Auto-Tune** - per-pad mic recording and audio file loading, Volume, Pitch (-12 to +12 st), Start Trim (0-85%), Reset Pad, and **Auto-Tune**: on/bypass toggle (bypass restores the original recording), Key, Scale (Major, Minor, Minor Pentatonic, Chromatic), Retune Strength 0-100%, and Apply. Auto-Tune uses autocorrelation pitch detection (80-800 Hz) and TD-PSOLA pitch shifting.

## Files

- `index.html` - the whole app (HTML, CSS, JS inline)
- `manifest.webmanifest` - web app manifest for Add to Home Screen
- `icon.svg`, `icon-192.png`, `icon-512.png` - app icons

## Notes

- Microphone recording needs HTTPS (GitHub Pages provides it) and mic permission.
- Samples, patterns and effect settings live in memory only; reloading the page resets them.
