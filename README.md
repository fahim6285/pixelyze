# Pixelyze

![Pixelyze, cell counting](docs/cell-counting.jpg)

An image analytics workbench that runs in the browser. Load an image, build a preprocessing and postprocessing pipeline step by step, see the result live, plot the analytics, and export the pipeline as Python code. Images stay in your browser and are never uploaded.

**Live app:** https://fahim6285.github.io/pixelyze/

## What it does

- Opens PNG, JPEG, WebP, GIF, BMP, SVG, AVIF, 16-bit TIFF, DICOM, PGM/PPM, NumPy `.npy` and CSV matrices.
- Preprocessing: resize, crop, rotate, colour and channel tools, brightness, gamma, log, CLAHE, histogram equalisation, blur, median and bilateral filters, sharpening, noise models, FFT filtering, edges, Canny and more.
- Postprocessing: thresholding, HSV colour masks, k-means clustering, morphology, fill holes, skeletonise, distance transform, object labelling and mask overlays.
- Quick presets: medical contrast enhancement, cell counting, leaf lesion segmentation, edge extraction, noise robustness, augmentation, frequency smoothing, CNN input normalisation.
- Analytics and a data plotter, with Original, Preprocessed, Final and Compare views.
- Export the pipeline as Python code or JSON. Light and dark themes.

![Leaf lesion segmentation](docs/leaf-lesions.jpg)

## Run it yourself

Open `index.html` in a browser, or serve the folder with a static server. A few libraries load from public CDNs, so an internet connection is needed for TIFF and plotting features (see [CREDITS.md](CREDITS.md)).

## Important

A teaching and exploration tool, not a medical device. See [DISCLAIMER.md](DISCLAIMER.md).

## Licence

MIT, see [LICENSE](LICENSE). Designed by Fahimuddin Shaik.
