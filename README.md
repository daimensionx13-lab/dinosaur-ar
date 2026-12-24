# Dino AR — WebAR starter

This repository contains the MindAR + Three.js image-tracking page.

## Current status
- `index.html` is uploaded.
- The dinosaur target PNG and compiled `.mind` file are not yet in this repository.
- Image tracking will not start until `targets/dinosaur.mind` is added.
- The 3D T-Rex is loaded from the Mint CDN; MindAR and Three.js are loaded from jsDelivr. This is therefore not fully offline/self-hosted.

## Compile the image target
1. Obtain the dinosaur target image.
2. Open https://hiukim.github.io/mind-ar-js-doc/tools/compile/
3. Upload the image and compile it.
4. Download the generated file and name it `dinosaur.mind`.
5. Put it in the `targets/` folder in this repository.

## Hosting
Enable GitHub Pages for this repository, using the `main` branch and `/(root)`. The site needs HTTPS for camera access.

## Model
https://mint.gg/free-3d-models/low-poly-t-rex-dinosaur
Check the model page for current licence terms before redistribution.
