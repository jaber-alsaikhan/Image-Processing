# Lab 9 — Morphological Operations

**ARTI 404 — Image Processing** · Session 9

The lab came as a reference notebook, **Lab 9 - Morphological Operations**, and a task
sheet with two tasks. Both are in [`lab9.ipynb`](lab9.ipynb), with a PDF export in
[`lab9.pdf`](lab9.pdf). The notebook is committed with its outputs and figures embedded,
so the results can be read without running it.

## Running it

The notebook needs `opencv-python`, `numpy` and `matplotlib`. Open `lab9.ipynb`, select
an interpreter that has them installed, then **Run All**. Nothing is random, so the pixel
counts are the same every run.

## Images

| File | Used in |
| --- | --- |
| `images/erosion.jpg` | Part A, erosion and dilation (black letters A-Z on white, 947x807) |
| `images/open_closing.jpg` | Part A, opening (white blobs with fine noise, 460x307) |
| `images/closing.jpg` | Part A, closing (a white block shape with slots and notches, 716x402) |
| `images/boundary.jpg` | Part A, boundary extraction (a head silhouette, 436x533) |
| `images/balls.png` | Part B, the new image for Task 1 and Task 2 (15 numbered balls in a triangle, 1274x1234) |

## What the notebook does

### Part A — Operations from the reference notebook

1. **Erosion** of the letters with 3x3, 7x7 and 11x11 square kernels.
2. **Dilation** with the same kernels, plus a check that erosion and dilation are duals
   (eroding the white page = dilating the black letters).
3. **Opening** (5x5) on the noisy blobs: 116 → 91 objects, with an image of what was
   removed.
4. **Closing** (45x45) on the block shape: fills the slot, the small black square and the
   notches between the teeth, and leaves the gaps wider than the kernel.
5. **Boundary extraction**: morphological gradient, internal boundary
   (original − eroded) and external boundary (dilated − original).

### Part B — Lab task

`balls.png` is binarized with `THRESH_BINARY_INV` so that the rings, digits and frame
(black on white in the image) become the white foreground that OpenCV operates on.

**Task 1.** Erosion and dilation (3x3, 7x7, 11x11), opening and closing (15x15) on the
balls image, each shown on the full image and on a zoomed crop of balls 4, 5, 7 and 8.
The 15x15 size sits between the thin parts (digits 12-17 px, frame 12 px) and the thick
rings (about 50 px), so opening removes the digits and frame and keeps the rings, and
closing fills the inside of the digits.

| Result | White % | Objects |
| --- | --- | --- |
| Original | 31.83 | 23 |
| Erosion 7x7 | 25.32 | 23 |
| Erosion 11x11 | 21.01 | 70 (digits break apart) |
| Dilation 7x7 | 38.13 | 23 |
| Dilation 11x11 | 42.11 | 17 (two-digit numbers merge) |
| Opening 15x15 | 26.23 | 9 |
| Closing 15x15 | 32.82 | 17 |

**Task 2.** Erosion and dilation with square, cross and ellipse structuring elements
(`cv2.getStructuringElement`) of size 3x3, 5x5 and 7x7, shown as grids (full image and
zoomed crop), a table of pixels changed, difference images and a close-up of one digit.

| Shape | Size | Pixels removed by erosion | Pixels added by dilation |
| --- | --- | --- | --- |
| Square | 3x3 | 33,979 | 33,720 |
| Square | 5x5 | 68,081 | 66,752 |
| Square | 7x7 | 102,289 | 99,122 |
| Cross | 3x3 | 27,266 | 27,186 |
| Cross | 5x5 | 54,439 | 54,006 |
| Cross | 7x7 | 81,522 | 80,439 |
| Ellipse | 3x3 | 27,266 | 27,186 |
| Ellipse | 5x5 | 59,583 | 58,840 |
| Ellipse | 7x7 | 87,029 | 85,318 |

The effect grows linearly with the kernel size (each edge moves `(k − 1) / 2` px), and for
every size the order is square > ellipse > cross. At 3x3 OpenCV's ellipse is the same
kernel as the cross, so the results are identical. The shapes differ only on curved and
diagonal edges, and the kernel shape shows in the corners of the result: blocky with the
square, diamond-shaped with the cross, rounded with the ellipse. The ellipse suits this
image best because the balls are round. The full explanation is in the notebook.

### Fixes to the manual's code

- The reference notebook loads `Erosion.jpg`, but the file provided is `Erosion2.jpg`; it is
  saved as `images/erosion.jpg` and every cell loads its image from `images/`.
- The letters are black on white, so with `THRESH_BINARY` the **page** is the foreground:
  the reference's "erosion" makes the letters thicker and its "dilation" makes them
  thinner. The notebook keeps the reference result and adds the `THRESH_BINARY_INV`
  version, where the letters are the foreground and the operations do what their names
  say. The same inversion is used for `balls.png`.
- The dilation cell stored its results in variables named `eroded_img*`, and the closing
  cell's comments and title said "Opening" / "with Noise"; both are renamed.

## Resources

- <https://docs.opencv.org/4.x/d9/d61/tutorial_py_morphological_ops.html>
