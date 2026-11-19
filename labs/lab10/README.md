# Lab 10 — Image Segmentation and Feature Extraction

**ARTI 404 — Image Processing** · Session 10

The lab covers two examples from the lab manual, Canny edge detection and Harris corner
detection, then simple thresholding and the assessment task, Otsu's thresholding. All of
it is in [`lab10.ipynb`](lab10.ipynb), with a PDF export in [`lab10.pdf`](lab10.pdf). The notebook is committed with its outputs and
figures embedded, so the results can be read without running it.

## Running it

The notebook needs `opencv-python`, `numpy`, `matplotlib` and `scikit-image`. Open
`lab10.ipynb`, select an interpreter that has them installed, then **Run All**. Nothing
is random, so the results are the same every run.

## Images

No image files are needed. Every image comes from `skimage.data`:

| Image | Used in |
| --- | --- |
| `data.camera()` | Task 1, Canny edge detection (cameraman, 512x512) |
| `data.checkerboard()` | Task 2, Harris corner detection (200x200, resized to 400x400) |
| `data.coins()` | Simple thresholding and Q1, Otsu's thresholding (303x384) |

## What the notebook does

### Task 1 — Canny edge detection

`cv2.Canny(img, 100, 200)` on the cameraman image. Canny runs five steps: Gaussian blur,
gradients, non-maximum suppression, double thresholding and hysteresis, so the result is
thin, connected edges. The upper threshold is twice the lower one, following the
`T_high ≈ 2–3 × T_low` rule of thumb.

### Task 2 — Harris corner detection

`cv2.cornerHarris(gray, blockSize=2, ksize=3, k=0.04)` on a checkerboard. The response
is dilated, every pixel above `0.01 × max` is kept, and each corner is drawn as a filled
red dot (radius 7, `(0, 0, 255)` in BGR). The checkerboard is resized with
`INTER_NEAREST` so the square edges stay sharp.

### Simple (global) thresholding

A fixed threshold `T = 127` with `cv2.THRESH_BINARY` on the coins image.

### Q1 — Otsu's thresholding (assessment task)

`cv2.threshold(img, 0, 255, cv2.THRESH_BINARY + cv2.THRESH_OTSU)` chooses `T` by
maximizing the between-class variance. The notebook shows the original image, its
histogram with the Otsu threshold and the fixed `T = 127` marked, and the thresholded
image.

| Method | Threshold | White pixels |
| --- | --- | --- |
| Fixed | 127 | 29.62% |
| Otsu | 107 | 38.78% |

Otsu places `T` in the valley between the dark background peak (around 40) and the
brighter coin intensities, so it keeps more of each coin than the fixed threshold does.
The background is brighter at the top of the image, so a few background pixels there
still pass the threshold; a single global `T` cannot handle uneven lighting, which is
what adaptive thresholding (`cv2.adaptiveThreshold`) is for.

The notebook ends with a summary table of the edge detection, feature extraction and
segmentation techniques and their OpenCV functions.

## Resources

- <https://docs.opencv.org/4.x/da/d22/tutorial_py_canny.html>
- <https://docs.opencv.org/4.x/dc/d0d/tutorial_py_features_harris.html>
- <https://docs.opencv.org/4.x/d7/d4d/tutorial_py_thresholding.html>
