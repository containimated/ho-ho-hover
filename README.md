# Ho Ho Hover!

Guide Santa and his reindeer over a snowy village using your voice. Play Solo Flight in Ho Ho Ho Only mode and try to beat the tablet’s best score.

## First flight

1. Open the game in a browser over HTTPS. Tap **Play** and allow the microphone.
2. Let the game listen to the room for a moment. Keep the device at a comfortable distance.
3. Say one “Ho” at each prompt. Start softly, then use your normal voice, then a little louder. There’s no need to shout.
4. Practise on **Ready to fly**. Watch the meter and try to keep Santa level. Tap **Fly!** when you’re ready.

| Sound | Santa’s response |
| --- | --- |
| Silence | Descend |
| Quiet “Ho” | Hover |
| Normal “Ho” | Rise gradually |
| Louder “Ho” | Rise quickly |

A single short “Ho” moves Santa. Try a quick “Ho, ho!” to keep going. There’s no need to wait between sounds. Aim for the gap between the icicles and the chimney. Clearing a gap earns one point and collecting a present earns another.

**Fly again** reuses your sound check. Choose **New player** when passing the device to someone else. If the room gets noisier, pause and use **New sound check** to recalibrate without losing your place.

## Microphone and scores

The game compares the sound of your voice with the examples you gave during calibration. A similar vowel or another nearby voice may register. If Santa barely moves, redo the sound check using the same short “Ho” you use in flight. If he climbs too easily, try more distinct volume levels.

Audio is analysed on the device. The game does not save or upload voice recordings. Pause, leave the game or finish a flight to turn off the microphone. The best score stays in this browser’s local storage when available. Clearing site data will reset it.

## GitHub Pages

The entire game is in `index.html`, including the pixel art. Keep this file at the top level of the repository. There are no dependencies to install or build steps to run.

Publish the `main` branch from `/(root)` in the repository’s **Settings → Pages**. Share the resulting HTTPS link with players. Open it directly in a browser that supports microphone access.
