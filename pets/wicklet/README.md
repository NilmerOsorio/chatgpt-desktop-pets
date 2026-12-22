# Wicklet

Wicklet is a copper lantern with two chunky boots and a smiling amber flame. He takes short, bouncy steps when dragged and leans forward with his boots planted while a Work chat is active.

![Wicklet stepping right and left, settling after release and flickering while working](preview.gif)

## Install on Windows

Copy `pet.json` and `spritesheet.png` into `%USERPROFILE%\.codex\pets\wicklet\`. Keep both filenames together so the manifest can find the sheet. In ChatGPT Desktop, open **Settings → Pets**, select **Refresh**, then select **Wicklet**. If the overlay is hidden, press **Windows + Alt + P**.

The first installation used **Settings → Pets → Create pet** to hatch Wicklet. The repository contains byte-for-byte copies of the manifest and sprite sheet written by the hatch. The copy-and-refresh steps above reproduce that layout. See the [official desktop Pets instructions](https://learn.chatgpt.com/docs/pets).

## Verification

| Check | Result |
| --- | --- |
| App and platform | ChatGPT Desktop for Windows, build `26.1215.8310.0` |
| Native atlas | V2 RGBA PNG, 1,536 × 2,288 pixels, eight columns by eleven rows of 192 × 208 pixel cells |
| Structure | The packaged PNG passed Pets preflight with zero errors. The nine animation rows, sixteen directional gaze cells and neutral cell are populated. Unused cells are transparent. |
| Live desktop playback | The maintainer reported steps in both drag directions and a return to a standing pose after release. During an active Work chat, Wicklet leaned forward and flickered with both boots planted. |
| Idle and pointer tracking | The atlas shows a blink, gentle flame changes and sixteen directional eye poses. The maintainer saw no eye or flame movement in the initial live check. |
| Waiting for input | A distinct waiting row is present in the atlas. Live confirmation is pending. |
| Other reactions | Waving, jumping, failure and review are present in the atlas. Individual desktop observations are pending. |

The GIF shows the two drag cycles, the neutral pose after release and the active Work animation using frames from the final atlas. The desktop runtime controls its own playback timing.

## Check playback on Windows

1. Show Wicklet with **Windows + Alt + P** if hidden. Drag him slowly to the left and right, releasing between directions. Watch for matching steps and a return to a standing pose.
2. With no Work chat running, watch for a blink and a gentle flicker. Move the pointer around Wicklet and watch his eyes for small changes in direction.
3. In a separate **Work** chat started in the desktop app, ask ChatGPT to use the interactive question tool to offer a choice between Amber and Copper, then switch away from that chat. Watch for Wicklet's planted stance and quicker flicker while the chat works. Leave the question unanswered and check for the upward-looking waiting pose when the bell shows **Needs input**. See the [official pet status guide](https://learn.chatgpt.com/docs/pets#understand-pet-status).

## Artwork

Wicklet was created for this project from original character direction by NilmerOsorio. The sprite artwork was produced through ChatGPT Desktop's pet creation workflow, and the preview uses frames from the final atlas. The maintainer approved the artwork for publication with this package. The repository's [MIT licence](../../LICENSE) covers original project code and documentation.
