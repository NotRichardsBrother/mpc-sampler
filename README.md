# NPC-27 Studio Rack - Beat-Maker & Sampler

A standalone, mobile-first beat maker and sampler that runs entirely in the browser. No installs, no dependencies. Drum sounds are synthesized in the browser; the Sero Slicer also ships 6 real public-domain vocal/gospel recordings.

**Live app:** https://notrichardsbrother.github.io/mpc-sampler/

## Studio rack home screen

The app opens on a vertical studio hardware rack with metal rails and mounting screws. Each of the 4 units has its own size, shape and faceplate. Tap any unit (or its ZOOM IN button) to zoom into it, and use **BACK TO RACK** to return. A master transport bar (Play, Rec, Stop, BPM) stays visible in every view, so the beat keeps playing while you move between modules.

A skin switcher in the rack header changes the look of the rack: **Industrial Metal** (default), **Grimy Purple**, **Warm Wood**, **UFO Graffiti**.

1. **NPC-27 Sampler** (tall 3U brushed-aluminum drum machine with the deadpan gray NPC head emblem) - backlit green LCD (transport state, BPM, swing, preset, selected pad and its source, step and waveform indicator), big PLAY (green LED) and REC (red LED, live overdub) buttons, Stop, Metronome, Tempo 60-180, Tap Tempo, Swing 0-60%, Master volume, Boom Bap / Trap / House / Empty presets, 16 matte rubber pads in classic bottom-up order, and a 16-step sequencer for the selected pad.
2. **Sero Slicer** (2.5U deep metallic purple loop slicer) - bring-your-own-sample loop slicer with a dropdown of 6 public-domain vocal/gospel loops, **Load Audio File** and **Rec from Mic**. The loaded audio is drawn on a waveform split into 8 slices; tap a slice or one of the 8 dedicated slice pads (S1-S8) to play it. A **PADS | KEYS** toggle switches to a chromatic piano keyboard (with OCT - / OCT +) that plays the selected slice melodically. Also: Pitch, Filter, Level, Play Loop, Send Slice to NPC Pad, Map 8 Slices to Pads 9-16, Clear Sample.
3. **FX & Grit Rack** (2U gunmetal outboard unit) - live master effects: **Vinyl LP** (warmth, rolled-off highs, crackle, 0-100%), **El-P / Killer Mike Grit** (RTJ-style overdrive, hard bus compression and sub punch, 0-100%), Low-Pass Filter, Lo-Fi Bitcrush, Dub Delay/Echo with feedback, and Vinyl Crackle. Plus 8 digital sound effects (Laser Zap, Vinyl Scratch, Tape Stop, Sub Drop, Airhorn, Cyber Riser, 8-Bit Glitch, Dub Siren) that you can play live or assign to any pad.
4. **Mic & Auto-Tune** (slim 1U preamp strip) - per-pad mic recording and audio file loading, Volume, Pitch (-12 to +12 st), Start Trim (0-85%), Reset Pad, and **Auto-Tune**: on/bypass toggle (bypass restores the original recording), Key, Scale (Major, Minor, Minor Pentatonic, Chromatic), Retune Strength 0-100%, and Apply. Auto-Tune uses autocorrelation pitch detection (80-800 Hz) and TD-PSOLA pitch shifting.

## Sample loops (public domain)

The Sero Slicer loops are short excerpts of pre-1929 recordings by the Fisk Jubilee Singers, the Tuskegee Institute Singers and the Booker Male Quartet (Library of Congress National Jukebox / Great 78 Project digitizations). In the US, sound recordings published before 1923 are in the public domain as of January 1 of the following 100 years; the 1924 recording is pre-1925 and similarly public domain.

## Files

- `index.html` - the whole app (HTML, CSS, JS inline)
- `samples/*.mp3` - the 6 public-domain Sero Slicer loops
- `skins/*.jpg` - skin textures
- `manifest.webmanifest` - web app manifest for Add to Home Screen
- `icon.svg`, `icon-192.png`, `icon-512.png` - app icons

## Notes

- Microphone recording needs HTTPS (GitHub Pages provides it) and mic permission.
- Samples, patterns and effect settings live in memory only; reloading the page resets them.
