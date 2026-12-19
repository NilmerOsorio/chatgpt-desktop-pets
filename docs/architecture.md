# Project architecture

ChatGPT Desktop renders the pets and chooses their animations. This repository will organise, check and distribute the inputs to that runtime.

## Package boundary

Each character will live in `pets/<pet-id>/` using a stable lowercase, hyphenated identifier. Its package should hold the sprite sheet, a preview, character metadata and documentation with credits and permissions. The first installation test will establish which files and fields ChatGPT Desktop consumes and which belong to the catalogue. The package template will follow that result.

## Shared tooling

Validation and preview generation will use a shared specification for verified sprite versions. The utilities will read package inputs and work across characters. A new character should require a new package and catalogue entry, with shared code changes reserved for changes to the format or workflow.
