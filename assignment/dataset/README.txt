GEOMETRIC SHAPES DATASET

Contents:
- images/: five synthetic 800x600 RGB images.
- ground_truth_counts.csv: exact total and per-shape counts for each image.

Image properties:
- Black, filled geometric shapes on a plain white background.
- Shapes are separated and do not overlap.
- Categories: circles, triangles, squares, rectangles.
- Images are designed for introductory thresholding, morphology, contour detection and counting.

Use:
1. Load one image using OpenCV.
2. Convert to grayscale.
3. Apply binary thresholding (black foreground).
4. Apply morphology only if needed.
5. Detect external contours and filter by contour area.
6. Count the accepted contours.

Note:
The dataset is synthetic and intentionally simple. It is appropriate for a basic lab exercise, not for evaluating real-world object detection.
