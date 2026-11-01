# Lab 8 — Edge Detection

**ARTI 404 — Image Processing** · Session 8

The lab came as a reference notebook, **Lab 8 - Edge Detection**, and a task sheet with
two tasks. Both are in [`lab8.ipynb`](lab8.ipynb), with a PDF export in
[`lab8.pdf`](lab8.pdf). The notebook is committed with its outputs and figures embedded,
so the results can be read without running it.

## Running it

The notebook needs `opencv-python`, `numpy` and `matplotlib`. Open `lab8.ipynb`, select
an interpreter that has them installed, then **Run All**. Nothing is random, so the edge
counts are the same every run.

## Images

| File | Used in |
| --- | --- |
| `images/kid1.jpg` | Part A, the reference notebook's image for every detector |
| `images/butterfly.jpg` | Part B, the new image for Task 1 and Task 2 (a monarch butterfly on clover, 800x532) |
| `images/bird.png` | Part B, Task 1 repeated on a grayscale photo |
| `images/coins.png` | Part B, Task 1 repeated on coins on a flat background |

## What the notebook does

### Part A — Edge detectors from the reference notebook

Runs each detector from the reference notebook on `kid1.jpg`:

1. **Sobel:** 5x5 Gaussian blur, `cv2.Sobel` in x and y, gradient magnitude. Also
   compares Sobel on the colour image, the gray image and the blurred image, as the
   manual suggests.
2. **Roberts:** the 2x2 cross kernels with `cv2.filter2D`, with the manual's
   Roberts-vs-Sobel comparison table.
3. **Prewitt:** the 3x3 Prewitt kernels with `cv2.filter2D`.
4. **Canny:** `cv2.Canny(gray, 100, 200)`.
5. **Multi-channel Canny:** Canny on each of B, G, R, combined with `bitwise_or`.
6. **LoG:** Gaussian blur and `cv2.Laplacian(ksize=5)`, plus the zero-crossing map.
7. **DoG:** `GaussianBlur(σ=1) − GaussianBlur(σ=2)`, normalised and thresholded.
8. **Colour gradient:** Sobel magnitude per channel, combined as
   `sqrt(Gb² + Gg² + Gr²)`.

### Part B — Lab task

**Task 1.** Sobel, Prewitt and Canny on `butterfly.jpg`, shown as the original plus the
three edge maps, with a zoomed crop of one wing and a comparison of the methods. The same
three detectors are also run on `bird.png` and `coins.png`.

**Task 2.** Canny on `butterfly.jpg` with three threshold pairs, side by side and on two
zoomed crops (a wing tip and the background), plus a sweep of the High threshold from 30
to 300:

| Low | High | Edge pixels | % of image |
| --- | --- | --- | --- |
| 30 | 90 | 53,410 | 12.55% |
| 50 | 150 | 38,430 | 9.03% |
| 100 | 200 | 26,682 | 6.27% |

Higher thresholds give fewer, shorter, cleaner edges. (30, 90) keeps every detail but
fills the orange wing panels with texture and noise edges; (50, 150) keeps the full wing
pattern with much less clutter; (100, 200) keeps only the strongest edges (veins and white
dots), but weaker real edges such as the wing border and the leaves break into fragments.
The full explanation is in the notebook.

### Fixes to the manual's code

- `np.uint8(np.absolute(magnitude))` wraps values above 255 around modulo 256 instead of
  clipping them, so the **strongest** edges came out dark. On `kid1.jpg` this hit 363
  Sobel pixels and about 22,700 LoG pixels. The edge maps are clipped to [0, 255] with a
  `to_uint8` helper instead, and the notebook shows the before/after.
- `best_color_edge_detector` returned the string `"Image not found."` on a missing file,
  which then failed when unpacked into `original, edges`; it raises `FileNotFoundError`.
- The DoG cell computed the thresholded map (Option B) but never showed it; it is now
  displayed next to the normalised map.

## Resources

- <https://docs.opencv.org/4.x/da/d22/tutorial_py_canny.html>
- <https://docs.opencv.org/4.x/d5/d0f/tutorial_py_gradients.html>
