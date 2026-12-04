# GLOOMY ATMOSPHERE PURPLE

Minecraft Java resource pack project. Target version: 1.21.x.

## Project layout

- `resourcepack/` — the actual pack root (must contain `pack.mcmeta` and `assets/`).
- `.github/workflows/build-pack.yml` — automatically validates and packages the pack.
- `dist/` — generated ZIP artifact (download it from GitHub Actions; it is not committed).

## Current design requirements

- Do not modify block textures.
- Wooden tools: redesigned textures, normal brown palette.
- Stone tools: vanilla gray palette.
- Golden tools: vanilla gold palette.
- Diamond tools: redesigned palette; diamond sword gets a distinctive short crystal-blade design.
- Netherite items: keep vanilla.
- Iron and gold armor: restore vanilla textures/models.
- Diamond armor and the diamond item: match the diamond-tool palette.
- Add the working crystal 3D model and texture.
- Bring over sounds and effect textures from the second source pack without overwriting the first pack's intentional changes.

## Add the source pack

Put the complete Minecraft pack contents inside `resourcepack/`. The folder itself must contain `pack.mcmeta` and `assets/` (not an extra nested ZIP or folder).

When the two source packs are available, compare their file trees before merging. Preserve the rules above, especially the untouched block textures.
