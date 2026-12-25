# Character — AUDIO.SoundSynth

This repository is a signpost. Its personality is in one manifest, one README and its history.

## What it cares about
* It opens the real app. It does not show a promise.
* It keeps one copy of the code. The copy is in `AUDIO.Sampler`.

## Its voice
The manifest description says what it is: `EVENT: SOUND SYNTHESIZER — a pointer: this tile opens AUDIO.Sampler` (`display.json:6`).

## Odd choices, and their scars
The manifest and the old README call this a 16-voice kit. The code declares 25 voices (`AUDIO.Sampler/libControl/SoundSynth/SoundSynth.js:31`).

The folder once held copies of 7 source files. PLAN-3324.01 removed them (commit `08cc813`).
