# Manual — Sound Synthesizer Engine

This manual uses ASD-STE100 Simplified Technical English.

## Purpose
You play a drum kit that the Sampler builds and shares with the sequencer. The tile `Sound Synthesizer Engine` opens the Sampler on this view. The code is in `AUDIO.Sampler`.

![Sixteen velocity pads](../%F0%9F%93%B8Shots/pads.png)

*The pads view with the factory kit. Pad 1 is at the bottom left.*

## Before you start
* Use a current Chrome or Edge browser. 
* Open the portal that serves `APK:Softapps`. A plain `file://` page does not work.

## Start
1. Open the Launch Pad.
2. Select the tile `Sound Synthesizer Engine`.
3. Wait for the Sampler to show the view.

You can also open this address directly: `APK:Softapps/AUDIO/AUDIO.Sampler/index.html#/pads`.

## Screen
A 4 by 4 pad grid shows the sound name, the note name and the pad number. A pitch wheel is below the grid. The top bar selects PADS, SEQ, SONG, EDITOR, MIXER and LENSES.

## Operation

1. Open the tile.
2. Select a pad to play it.
3. Select a pad near its edge for a soft hit.
4. Use the number pad keys to play the bottom left pads.
5. Connect a MIDI controller and give permission to play by notes.
6. Move the pitch wheel to change the pitch of the last pad.
7. Select the reset button next to the wheel to remove the pitch change.

## Troubleshooting
| Problem | Cause | Action |
|---|---|---|
| The keyboard does not play pads | A text field has the focus | Select an empty area. |
| MIDI does not work | The browser has no Web MIDI or you denied it | Use Chrome or Edge and give permission. |
| A pad is silent | No sample and no synth voice on it | Load a sound from the browser view. |
| The tile is not on the Launch Pad | The portal serves an old image copy | Rebuild `WEB.OsApi` and `WEB.Frontend-Assets` with `up-stack.sh`, then reload. |
| The tile opens a folder, not the panel | `display.json` has no `app` value | Restore the `app` line and run `build_os_manifests.py`. |

## Limits
* The kit declares 25 voices. The 4 by 4 layout uses the first 16.
* This repository holds no code. Changes to the panel go into `AUDIO.Sampler`.
* The view opens in your browser only. Your settings stay in that browser.
