# Computer Vision Coursework

Python and OpenCV notebooks from a computer vision course at Shahid Beheshti University. The coursework covers edge detection, color processing, geometric fitting, and feature-based image stitching.

## Panorama stitching

The [panorama notebook](S4E1.ipynb) combines five overlapping photographs into a **1,599 × 1,458** panorama. It compares Harris, SIFT, and ORB keypoints, matches SIFT descriptors using Lowe's ratio test, estimates homographies with RANSAC, and blends the warped images.

![Panorama stitched from five overlapping photographs](panorama_final.jpg)

## Exercises

| Notebook | What it covers |
| --- | --- |
| [Canny from scratch](exercises/01-canny-from-scratch/first.ipynb) | Gaussian smoothing, gradient estimation, non-maximum suppression, double thresholding, and hysteresis |
| [Edge detector comparison](exercises/02-edge-detector-comparison/second.ipynb) | Sobel, Prewitt, Laplacian of Gaussian, and OpenCV Canny, compared using edge-pixel ratios and variance |
| [Color models](exercises/03-color-models/third.ipynb) | Color-space conversions and channel visualization |
| [Grayscale to color](exercises/04-grayscale-to-color/fourth.ipynb) | Grayscale processing and custom pseudocolor maps |
| [Coin detection](exercises/05-coin-detection/E2.ipynb) | Circular Hough detection and RANSAC circle fitting using the [OpenCV sample image](https://docs.opencv.org/4.x/coins.jpg) |

The first four exercise folders also contain their original Persian reports with the student number removed.

## Run locally

From the repository root, install the dependencies and start Jupyter:

```bash
python -m pip install -r requirements.txt
python -m notebook
```

Open a notebook and run its cells in order. Each notebook's input images are in the same folder as the notebook. Running the panorama notebook regenerates `panorama_final.jpg`.
