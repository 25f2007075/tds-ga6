# Chart Without a CSV Extraction

## Overview
This project extracts exact daily revenue data from an interactive HTML5 canvas chart using headless Chromium via Playwright and decodes the bitmap digit tooltips into integer USD values.

## Methodology
1. **Rendering & Screenshot**: Loaded the chart page in headless Chromium (`playwright`), waited for the `<canvas>` and date selection buttons (`#dates button`) to render, and captured a full-page screenshot (`chart.png`).
2. **Metadata Extraction**: Extracted the `assignment` ID from the page DOM.
3. **Interactive Tooltip Decoding**: Clicked each date button (`D01` through `D12`) to display its tooltip (`#tooltip img`), which embeds the exact whole-dollar amount as a base64-encoded bitmap PNG of scaled 5x7 pixel digits. Each digit block was segmented horizontally and matched against the 5x7 glyph map to recover the exact integer value.
4. **Verification**: Cross-checked every decoded integer against the visual tooltip images and the y-axis magnitudes shown on `chart.png`.

## Output Files
- `report.json`: Extracted assignment ID and date-to-integer revenue mapping.
- `extract.txt`: Reproducible Python/Playwright extraction script (using `<CHART_URL>` placeholder).
- `chart.png`: Full-page screenshot of the rendered chart.
