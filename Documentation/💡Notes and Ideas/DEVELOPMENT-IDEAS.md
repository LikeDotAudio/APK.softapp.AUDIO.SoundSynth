# Development ideas — AUDIO.SoundSynth

These ideas are visible in the files and the history. This page is not a plan. Roadmap items are only in the root `roadmap.htm`.

## One sample rate
The file `oaAudioRate.js` gives one rate to every audio context (`AUDIO.Sampler/libControl/SoundSynth/oaAudioRate.js:15`). Three modules once had three different fallbacks.

## Resident sounds
The comment says a sampler is judged on the gap between the hit and the sound (`AUDIO.Sampler/libControl/SoundSynth/oaResident.js:17`).

## The pointer can reverse
Add an `index.html` here and point `app` at it. Then the tile opens this repository. Nothing in the Launch Pad code needs a change.

## Why the code did not move here
The Sampler compiles all its panels into one bundle and tests that bundle. A separate repository for one panel needs a versioned module boundary. Nothing needs that boundary yet.
