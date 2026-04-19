# Blob Detection & Watershed Segmentation
Implementation of blob detection using Difference-of-Gaussians (DoG) and watershed-style segmentation via iterative minimum following. Applied to fluorescence microscopy images for nuclei detection and region segmentation.

## Techniques
- **Difference-of-Gaussians (DoG)** : Build a DoG scale-space stack and detect blobs as local minima
- **Morphological Reconstruction** : Clean up markers using grayscale reconstruction
- **Regional Minima Detection** : Identify pixels that are local minima in their 4-connected neighborhood
- **Iterative Minimum Following** : Watershed-style segmentation by propagating labels through iterative minimum-following until convergence

## Tech Stack
- Python
- NumPy, SciPy
- Matplotlib
- scikit-image

## Results
All outputs are embedded in the notebook and render directly on GitHub — open `blob_detection_watershed.ipynb` to see the visualizations.
