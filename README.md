# Image Processing

**ARTI 403/404: Image Processing** is a course about the basic ideas behind digital image manipulation. The main goal is to understand how digital images are represented, structured, and processed inside a computer.



## Labs

| Lab | Topic | Notes |
|---|---|---|
| [Lab 1](labs/lab1/README.md) | Basics of Programming with Python | Load, view, save, and change an image as a NumPy array using OpenCV, PIL, and scikit-image side by side |
| [Lab 2](labs/lab2/README.md) | Digital Image Fundamentals | Sampling and quantization, arithmetic operations, and set/logical operations on images |
| [Lab 3](labs/lab3/README.md) | Image Manipulations using OpenCV | Color space conversions, geometric transformations (resize, rotate, shear), and intensity transformations (negative, log, power-law) |
| [Lab 4](labs/lab4/README.md) | Intensity Transformations and Filtering (Spatial Domain) | Thresholding, contrast stretching, histogram equalization, and histogram matching |
| [Lab 5](labs/lab5/README.md) | Spatial Filtering – Smoothing and Sharpening | Unsharp masking, box and Gaussian smoothing, and Laplacian sharpening |
| [Lab 6](labs/lab6/README.md) | Frequency Domain | Laplacian filtering with the FFT, and Sobel edge detection in the frequency domain |
| [Lab 7](labs/lab7/README.md) | Laplacian Filter, and Mathematical & Statistical Filters | Laplacian sharpening, then removing Gaussian, salt & pepper, exponential, and uniform noise with mean and order-statistic filters |
| [Lab 8](labs/lab8/README.md) | Edge Detection | Sobel, Roberts, Prewitt, Canny, LoG, DoG, and colour edge detectors, then the effect of Canny's thresholds on a new image |
| [Lab 9](labs/lab9/README.md) | Morphological Operations | Erosion, dilation, opening, closing, and boundary extraction, then the effect of square, cross, and ellipse structuring elements of different sizes on a new image |
| [Lab 10](labs/lab10/README.md) | Image Segmentation and Feature Extraction | Canny edge detection, Harris corner detection, and simple thresholding, then Otsu's thresholding with the image, its histogram, and the result |



## Assignment

| Assignment | Topic | Notes |
|---|---|---|
| [Notebook](assignment/Jaber_Alsaikhan_2240006539.ipynb) · [Report](assignment/Jaber_Alsaikhan_2240006539_Report.pdf) | Counting Geometric Shapes | Grayscale conversion, inverse binary thresholding, morphological opening, and external contour detection with area filtering to count and number the shapes in `shapes_01.png` (8 detected, 8 expected) |



## Requirements

- Python 3.x
- `opencv-python`, `numpy`, `pillow`, `scipy`, `scikit-image`, `matplotlib`, `pandas` (assignment)

```bash
pip install opencv-python numpy pillow scipy scikit-image matplotlib pandas
```

If the repository's `.venv` is set up, activate it first (`.venv\Scripts\activate` on Windows) before running the notebooks.
