# Panorama Stitching

A computer vision coursework project that combines five overlapping photographs into a **1,599 × 1,458** panorama using Python and OpenCV.

## Method

1. Compare Harris, SIFT, and ORB keypoints on the first input image.
2. Match SIFT descriptors with a brute-force nearest-neighbor search and Lowe's ratio test.
3. Estimate successive homographies with RANSAC, warp each image onto the panorama canvas, and average pixels in overlapping regions.

The notebook uses five input photographs, `img1.png` through `img5.png`, and produces `panorama_final.jpg`.
