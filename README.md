# Happy JuJu

A background sound mixer that runs in the browser and installs as a PWA on iOS and Android.
Every sound is generated in the page with the Web Audio API, so there are no audio files.

- `index.html`: the whole app (markup, styles, script)
- `manifest.webmanifest`, `sw.js`, `icon-*.png`: PWA install and offline support
- `horn/`: phone horn stand STL files, `models.json` (the same STLs as base64, read by the app) and printing instructions
- `vendor/`: three.js r128 and OrbitControls for the 3D view

To host it, enable GitHub Pages for this repository (Settings > Pages > Deploy from a branch > `main`, `/root`).
