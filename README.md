# PLT to PDF

A free, single-page web app that converts HPGL plotter files (`.plt`) into PDF, right in your browser. Your file is parsed and converted on your device and is never uploaded to a server.

**Live site:** https://plt2pdf.30072004.xyz/

## Features

- **Drag and drop** a `.plt`, `.hpgl` or `.hgl` file, or browse for one
- **Live preview** of the drawing before you download
- **Page size:** A4, A3, A2, A1, Letter, or Fit to drawing
- **Orientation:** Auto, Portrait or Landscape
- **Line colour:** force black, pick a custom colour, or use per-pen colours (pens 1 to 8)
- **Line weight:** 0.5×, 1×, 1.5× or 2× stroke multiplier
- **Light and dark mode** with a toggle (follows your system preference on first load)
- **Material Design 3** interface that works on desktop and mobile
- **No build step, no backend:** one HTML file

## Usage

1. Open the site.
2. Drop in your PLT file.
3. Adjust the conversion settings if needed.
4. Click **Convert to PDF**, check the preview, then click **Download PDF**.

## Run locally

There is nothing to install. Clone the repo and open the file in a browser:

```bash
git clone https://github.com/<your-username>/<your-repo>.git
cd <your-repo>
# then just open index.html in your browser
```

Or serve it with any static server:

```bash
python3 -m http.server 8000
# visit http://localhost:8000
```

## Deploy to Cloudflare Pages

Since the app is a single static file, deployment is simple:

1. Make sure the HTML file is named `index.html` in the repo root.
2. In the Cloudflare dashboard, go to **Workers & Pages → Create → Pages → Connect to Git**.
3. Select this repository.
4. Leave the build command empty, and set the output directory to `/` (the repo root).
5. Click **Save and Deploy**.

## Supported HPGL commands

| Command | Behaviour |
|---------|-----------|
| `IN` | Accepted (no effect) |
| `SP` | Selects the pen; `SP0` lifts the pen |
| `PU` | Pen up, moves to the given coordinates |
| `PD` | Pen down, draws to the given coordinates |
| `PA` / `PR` | Absolute / relative plotting |
| `LT` | Ends the current stroke |
| `PW` | Parsed, but pen widths are not applied (use the Line weight setting instead) |

All other commands (`VS`, `WU`, etc.) are ignored.

## Known limitations

- **Arcs, circles and text labels** (`AA`, `AR`, `CI`, `LB`, etc.) are not supported. Only straight-line plotting is rendered.
- **Dashed line types** are not rendered; all lines are drawn solid.
- **Scaling** assumes the standard HPGL plotter unit of 40 units per mm (0.025 mm). With fixed page sizes, the drawing is scaled to fit the page.
- Files that rely on `IP`/`SC` scaling or `RO` rotation are not transformed.

## How it works

1. The file is read with the browser `FileReader` API.
2. The HPGL stream is tokenised into two-letter commands and their arguments.
3. Pen movements are grouped into path segments, and the drawing's bounding box is calculated.
4. A canvas preview is drawn with the Y axis flipped (HPGL is Y-up, screens are Y-down).
5. The PDF is generated with [jsPDF](https://github.com/parallax/jsPDF) using explicit `moveTo` / `lineTo` / `stroke` calls for each segment.

> **Note:** an earlier version used jsPDF's `lines()` method, which produced stray diagonal lines across the drawing. Switching to explicit `moveTo` / `lineTo` / `stroke` per segment fixed it.

## Privacy

Your PLT file is processed entirely in your browser and is never sent anywhere. The page does load [jsPDF](https://cdnjs.com/libraries/jspdf) from cdnjs and fonts and icons from Google Fonts, so it needs an internet connection the first time. To run fully offline, download those assets and reference them locally.

## Built with

- Vanilla HTML, CSS and JavaScript
- [jsPDF](https://github.com/parallax/jsPDF) 2.5.1
- [Material Design 3](https://m3.material.io/) design tokens, Roboto and Material Symbols
- Built with [Claude](https://claude.ai) and hosted on [Cloudflare Workers](https://workers.cloudflare.com)

## Contributing

Issues and pull requests are welcome. If a PLT file does not convert correctly, please open an issue and attach a small sample file (or the relevant section of it) if you can.

## License

Released under the [GNU General Public License v3.0](LICENSE).