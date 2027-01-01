# Paper fold mockup

A 3D mockup studio for folded print that runs in your browser. Open a PDF, pick a fold, turn it around and play the animation.

**Open it:** https://jamiederooij.github.io/paper-fold-mockup/

Your files are never uploaded. Everything happens on your own computer.

## Install it as an app

1. Open the link above.
2. **Chrome or Edge:** click **Install app** at the top of the panel, or the install icon in the address bar.
3. **Safari on a Mac:** File, then Add to Dock.
4. **iPhone or iPad:** Share, then Add to Home Screen.

After the first visit it also works offline.

## What it does

- **Artwork:** drop a PDF on Outside and one on Inside, open one PDF with both sides, or use one page per panel. Bleed is trimmed off automatically.
- **Sizes:** European (A1 to A6, B3 to B5) and US (Half letter to 24 × 36 in). Your PDF's size is recognised automatically.
- **Folds:** 23 folds, a folder with pockets, a stapled booklet you can browse, and a builder for your own fold.
- **Look:** paper type, weight and colour, foil and spot varnish, light, table colour or your own photo.
- **Motion:** easing, timing, camera moves and your own camera path, saved as MP4 video.
- **Print:** true-size templates with numbered panels, a check before printing, and print-ready PDFs.
- **Projects:** kept in your browser, or saved as a file.

Works best in a recent Chrome, Edge or Safari on a computer. Always make a paper dummy and check with your printer before you print.

## Run it yourself

There is nothing to build. Put the folder on any web server, for example:

```
python3 -m http.server
```

Then open http://localhost:8000. Opening `index.html` directly from disk will not work, because browsers block modules there.

When you change a file, also change `VERSION` in `sw.js`, so people who installed the app get the new one.

## Rights

© 2026 JamiedeRooij. All rights reserved.

The files in `vendor/` belong to their makers and keep their own licences, in `vendor/licenses/`: three.js, pdf-lib and mp4-muxer (MIT), PDF.js (Apache 2.0) and Instrument Sans (SIL Open Font License).
