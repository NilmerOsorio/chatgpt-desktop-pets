# Luma

Luma is a curious lilac music sprite who keeps time with a sunny amber tuning fork. She blinks, bobs and follows the pointer with her eyes and head.

![Luma's six-frame idle loop](preview.gif)

## Install on Windows

Copy `pet.json` and `spritesheet.png` into `%USERPROFILE%\.codex\pets\luma\`. Keep the two filenames together so the manifest can find the sheet. In ChatGPT Desktop, open **Settings → Pets**, select **Refresh**, then select **Luma**. If the overlay is hidden, press **Windows + Alt + P**.

The first installation used **Settings → Pets → Create pet** to hatch Luma. The hatch flow wrote the two native files to that folder. This repository contains byte-for-byte copies. The copy-and-refresh steps above reproduce the resulting layout. See the [official desktop Pets instructions](https://learn.chatgpt.com/docs/pets).

## Verification

| Check | Result |
| --- | --- |
| App and platform | ChatGPT Desktop for Windows, build `26.1215.5372.0` |
| Native atlas | V2 RGBA PNG, 1,536 × 2,288 pixels, eight columns by eleven rows, 192 × 208 pixels per cell |
| Structure | Nine animation states, sixteen gaze directions and one neutral gaze frame. The Pets validator reported zero errors. |
| Live desktop playback | Luma was selected and visible. The maintainer observed blinking, pointer-following gaze, matching run cycles when dragging left and right, and a return to idle after release. |
| Waiting for input | In a repeat test started in the installed desktop app, the Work chat appeared in the activity tray and Luma changed pose while it was waiting for an answer. An earlier test showed no visible reaction and its tray status is unknown. |
| Other reactions | Focused work, review, failure, waving and jumping are still to be verified individually on the desktop. Their frames are present in the validated atlas. |

The hatch report recorded four minor motion-continuity warnings and a visual review of each. The GIF shows the atlas's six idle frames at 160 ms per frame. The desktop runtime controls its own playback timing.

## Check playback on Windows

1. If Luma is hidden, show her with **Windows + Alt + P**. Drag her slowly to the left and right, releasing between directions. Watch for the matching run cycle and the return to idle when you let go.
2. In a separate **Work** chat, ask ChatGPT to use the interactive question tool to offer a choice between three song titles and three character names, then make the chosen list. Switch away while it works. Watch for focused work, then the waiting pose when the question appears. Answer the question, switch away again and look for the review pose while the result is unread.
3. If a pose fails to appear, check the activity bell under Luma. The desktop app reports **Running**, **Needs input**, **Ready** and **Blocked** according to the chat's state. Record whether the status appeared and whether Luma changed pose. See the [official pet status guide](https://learn.chatgpt.com/docs/pets#understand-pet-status).

## Artwork

Luma was created for this project from original character direction by NilmerOsorio. The sprites were generated with OpenAI ImageGen from a written brief. The animated preview uses frames from the final atlas. The maintainer approved the artwork for publication with this package. The repository's [MIT licence](../../LICENSE) covers the original software and documentation.
