# Architecture — AUDIO.SoundSynth

## Use
Open **Sound Synthesizer Engine** from the APK:OS Launch Pad, or `APK:Softapps/AUDIO/AUDIO.SoundSynth/index.html` on any portal (`/APK:Softapps/AUDIO/AUDIO.SoundSynth/index.html`). It shows a header ("Sound Synthesizer Engine") over an empty `<main id="app-viewport">`. To use the tool the entry is named for, open **AUDIO.Sampler**.

## Files
| File | Role |
|---|---|
| `display.json` | Manifest the Launch Pad reads: `id`, name, icon, group, `kind: web`, `app` path, declared topic `APK.audio/Gui/Display/SoundSynth`. |
| `index.html` | Static frame: inline `<style>`, one link to a missing `apkos.css`, no script, no audio context, no bus. |
| `Documentation/` | This wiki. |

## Where the code is
`AUDIO.Sampler/libControl/SoundSynth/`: `SoundSynth.js` (the shared 16-voice kit), `oaDrumkitAudio.js`, `oaAudioRate.js` / `oaResident.js` / `oaPadGrid.js`. The Sampler's `build.mjs` compiles it into `dist/app.js` (all 7 files) and `dist/fx.js` (the three sizing files); APK:OS sound pages load those bundles. Edit there and run that repo's `./build.sh` — nothing in this repository builds, loads or tests it.

## Data flow
None: no input is read, nothing is stored, nothing is sent.
