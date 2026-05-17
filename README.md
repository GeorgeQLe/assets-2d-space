# assets-2d-space

2D space-themed game assets (ships, planets, stations, asteroids, backgrounds)

## Stats

- **Total assets**: 1030
- **License**: CC0-1.0 (all Kenney assets are public domain)
- **Source**: [kenney.nl](https://kenney.nl)

## Source Packs

| Pack | Assets | License | Link |
|------|--------|---------|------|
| Kenney Planets | 54 | CC0-1.0 | [Link](https://kenney.nl/assets/planets) |
| Kenney Simple Space | 103 | CC0-1.0 | [Link](https://kenney.nl/assets/simple-space) |
| Kenney Space Shooter Extension | 562 | CC0-1.0 | [Link](https://kenney.nl/assets/space-shooter-extension) |
| Kenney Space Shooter Remastered | 311 | CC0-1.0 | [Link](https://kenney.nl/assets/space-shooter-remastered) |

## Structure

```
assets-2d-space/
├── assets/kenney/    # Organized by source pack
├── previews/         # Pack preview images
├── LICENSES/         # License files per pack
├── manifest.json     # Machine-readable asset index (1030 entries)
├── tags.json         # Genre, theme, style tags
└── README.md
```

## Usage

Browse `manifest.json` for the full asset index. Each entry includes:

```json
{
  "id": "kenney-<pack>/<asset-name>",
  "name": "Human Readable Name",
  "path": "assets/kenney/<pack>/...",
  "source": "Kenney <Pack Name>",
  "sourceUrl": "https://kenney.nl/assets/<pack>",
  "license": "CC0-1.0",
  "tags": [...],
  "fileType": "png|ogg|obj|..."
}
```

## License

All assets are **CC0-1.0** (Creative Commons Zero) — public domain, free for any use including commercial, no attribution required. See `LICENSES/` for original license files from each pack.
