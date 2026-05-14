# Surface Defect Detection using OpenCV

This project implements a classical computer vision pipeline for surface/semiconductor defect detection using OpenCV.

The pipeline uses grayscale preprocessing, Gaussian smoothing, Canny edge detection, morphological operations, and contour analysis to identify potential defect regions in images.

---

## Pipeline

1. Load image
2. Convert to grayscale
3. Gaussian blur for noise reduction
4. Canny edge detection
5. Morphological closing
6. Contour detection
7. Area filtering
8. Bounding box visualization

---

## Key Concepts

- Image preprocessing
- Gaussian filtering
- Sobel gradients
- Canny edge detection
- Morphological operations
- Contour extraction
- Noise filtering
- Parameter tuning for inspection systems

---

## Example Results

### Edge Detection

![Edges](results/edges.png)

### Final Detection

![Detection](results/final_detection.png)

---

## Future Improvements

- CNN-based defect classification
- Defect segmentation
- Automatic threshold optimization
- Real-time inspection pipeline
- Wafer map integration

---

## Technologies Used

- Python
- OpenCV
- NumPy
- Matplotlib
- Jupyter Notebook
