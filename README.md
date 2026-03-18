# image-host

Public image hosting for GitHub issues, READMEs, and documentation.

## Usage

Reference images via raw.githubusercontent.com:

```
https://raw.githubusercontent.com/krasmussen37/image-host/main/general/my-image.png
https://raw.githubusercontent.com/krasmussen37/image-host/main/topic-folder/chart.png
```

## Structure

```
├── general/              ← Single images, misc
├── autoresearchclaw/     ← AutoResearchClaw ACP report charts
├── <topic>/              ← Future batches grouped by topic
└── README.md
```

- `general/` — one-off images with no specific grouping
- `<topic>/` — batches of related images (e.g., a report with multiple charts)
- No further subdirectories — keep it flat within each folder

## Notes

- `raw.githubusercontent.com` has aggressive caching (~5-10 min). Append `?v=2` to bust cache if updating an image at the same path.
- For ForgeVista-specific assets, use [ForgeVista/fv-image-host](https://github.com/ForgeVista/fv-image-host) instead.
