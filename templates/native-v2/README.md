# Native V2 pet package template

Create `pets/<pet-id>/` with a lowercase, hyphenated identifier. Save the manifest below as `pet.json` and supply a transparent V2 PNG named `spritesheet.png` in the same folder.

```json
{
  "displayName": "Pet name",
  "description": "A short description of the companion.",
  "spriteVersionNumber": 2,
  "spritesheetPath": "spritesheet.png"
}
```

Use the [verified V2 atlas layout](../../docs/architecture.md#tested-v2-sprite-sheet). Add a preview and a package README recording the tested platform and app build, installation steps, observed playback, artwork sources and permission to distribute. See [Luma](../../pets/luma/) for the working example.
