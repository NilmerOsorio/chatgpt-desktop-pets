# Project architecture

ChatGPT Desktop renders the pets and chooses their animations. This repository will organise, check and distribute the inputs to that runtime.

## Package boundary

Each character lives in `pets/<pet-id>/` using a stable lowercase, hyphenated identifier. The native package contains `pet.json` and the sprite sheet it names. The repository also keeps an animation preview and package documentation with credits and permissions.

[Luma](../pets/luma/) is the first verified native V2 package. The Windows hatch flow produced a manifest with `displayName`, `description`, `spriteVersionNumber` set to `2`, and `spritesheetPath` set to `spritesheet.png`. The runtime loaded the package from the `luma` folder under `%USERPROFILE%\.codex\pets`. See the [manifest template](../templates/native-v2/) and [Windows installation and test notes](../pets/luma/#install-on-windows).

## Tested V2 sprite sheet

Luma uses a transparent RGBA PNG measuring 1,536 × 2,288 pixels. It has eight columns and eleven rows of 192 × 208 pixel cells. Rows and columns are numbered from zero. Frames begin at the left of each row, and unused cells are transparent.

| Row | Contents | Frames |
| ---: | --- | ---: |
| 0 | Idle, with a neutral gaze pose in column 6 | 6 + 1 |
| 1 | Running right | 8 |
| 2 | Running left | 8 |
| 3 | Waving | 4 |
| 4 | Jumping | 5 |
| 5 | Failure | 8 |
| 6 | Waiting for input | 6 |
| 7 | Focused work | 6 |
| 8 | Review | 6 |
| 9 | Looking up clockwise to 157.5° | 8 |
| 10 | Looking down clockwise to 337.5° | 8 |

The sixteen gaze frames advance clockwise in 22.5° steps from straight up. Luma's idle animation, cursor tracking, run cycles during a drag and waiting reaction were observed on Windows. The remaining states are present in the atlas and passed structural validation.

## Shared tooling

Validation and preview generation will use a shared specification for verified sprite versions. The utilities will read package inputs and work across characters. A new character should require a new package and catalogue entry, with shared code changes reserved for changes to the format or workflow.
