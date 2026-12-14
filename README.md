# CNC Graphite – Nipple Calculator (Offline Web App / PWA)

A mobile-first, 100% offline-capable website version of the **CNC Graphite Nipple Calculator** for iPhone, Android, and desktop browsers.

## Features
- **Calculator tab**: Chaser Quick Reference, Taper Length Correction (Head & Tail saved separately), Thread Size Correction (X-Axis), and Boss Dia Rectification — exact 3-decimal formulas.
- **CNC Offset tab (dark mode)**: Previous Day & Today Diameter/Length diffs, Machine 24 Facing Tool (Ratio 2:1 with IN HAND + 7-step Release), Machine 26 Turning Tool (Ratio 1:1), and Machine 21 Threading Tool (Ratio 1:1) — exact 4-decimal precision.
- **History & Files tab**: Automatically logs every calculation locally, supports search, category filters, part/batch notes, JSON backup export, CSV spreadsheet export, native iOS/Android Share sheet, and JSON file import/restore.
- **Offline PWA**: Includes `manifest.json` and `sw.js` Service Worker so it works offline after the first load and installs cleanly to the iPhone or Android Home Screen.

## How to update your GitHub Pages website
1. Open your GitHub repository (`worstone629/CNC-CALCULATOR`).
2. Click **Add file → Upload files**.
3. Upload all files from this folder (`index.html`, `manifest.json`, `sw.js`, `icon.png`, `.nojekyll`, `README.md`) to the `main` branch and click **Commit changes**.
4. Wait ~1 minute and open `https://worstone629.github.io/CNC-CALCULATOR/`.
5. On **iPhone 16 (Safari)**: tap **Share → Add to Home Screen → Add**.
