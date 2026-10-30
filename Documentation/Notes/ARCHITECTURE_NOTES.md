# Architecture Notes & Technical Specs — AUDIO.SoundSynth

## 🛠 Technical Specifications & Integration
`index.html` is a static frame: a header and an empty `<main id="app-viewport">`. It loads no
script, opens no audio context and touches no bus. `display.json` declares the topic
`APK.audio/Gui/Display/SoundSynth`; nothing in this repository publishes or subscribes to it.

The engine and panel this entry is named for are `AUDIO.Sampler/libControl/SoundSynth/`, compiled by
that repository's `build.mjs` into `dist/app.js` (all 7 files) and `dist/fx.js` (`oaAudioRate.js`, `oaResident.js`, `oaPadGrid.js`).
