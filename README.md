# coin-methodology

# Coin Metrology Project

A classical computer vision project that detects coins in photos, estimates their diameters in millimeters and totals their value in Jordanian Dinars (JOD). Built with OpenCV, without machine learning.

## Pipeline

1. **Preprocessing:** grayscale conversion and Gaussian blur.
2. **Segmentation:** Otsu thresholding against a dark background, then morphological closing and opening.
3. **Separating touching coins:** distance transform and watershed (images 4 and 6). Other images use connected components.
4. **Measurement:** equivalent diameter from the mask area, `d = 2·√(A/π)`.
5. **Calibration:** the largest detected object in each image is assumed to be 26.5 mm.
6. **Classification:** heuristic rules on mean HSV saturation and estimated diameter.

## Project structure

```
coin-metrology-project/
├── coin_metrology.ipynb   # Main notebook
├── images/                # Input photos (1.jpeg to 7.jpeg)
└── outputs/               # Annotated images and summaries
```

## Getting started

```bash
pip install opencv-python numpy notebook
cp coin_metrology.ipynb images/
cd images
jupyter notebook coin_metrology.ipynb
```

The notebook reads the images from its own folder, and writes `output_<name>.jpeg` and `results_summary.csv` there.

## Results

| Image | Scene | Coins (manual count) | Coins detected | Estimated total (JOD) |
|---|---|---|---|---|
| 1 | Isolated | 11 | 6 | 1.20 |
| 2 | Low light | 5 | 5 | 0.95 |
| 3 | Isolated | 4 | 4 | 0.85 |
| 4 | Touching / overlapping | 7 | 3 | 0.75 |
| 5 | Isolated | 4 | 4 | 0.85 |
| 6 | Cluster | 18 | 17 | 2.90 |
| 7 | Low light | 5 | 2 | 0.35 |

The detected count matches the manual count in 3 of 7 images. A matching count does not mean the denominations are correct.

## Limitations

- Touching and overlapping coins may be merged into one object.
- A merged object can become the calibration reference, which distorts every diameter in that image.
- Calibration assumes the largest object is 26.5 mm, which is not true for every photo.
- Color and size rules are not reliable for identifying denominations.
- Half dinar coins are not supported.

## Possible improvements

- Calibrate with a reference object of known size.
- Tune watershed markers, or try Hough Circle Transform.
- Add shape features to distinguish heptagonal coins from round ones.
- Evaluate against labeled ground truth.
