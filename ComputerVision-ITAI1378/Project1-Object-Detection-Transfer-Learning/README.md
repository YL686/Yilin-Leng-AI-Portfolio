# Project 1: Object Detection using Transfer Learning (L06)

## Problem Statement
Training deep object detection models from scratch requires massive labeled datasets and heavy computational resources. This project explores leveraging transfer learning with pre-trained vision architectures to accurately detect and localize objects on custom visual tasks.

## Approach
- Loaded a pre-trained object detection backbone and adapted the detection head for target object classes.
- Configured image preprocessing, bounding-box annotations, and training hyperparameters in Python.
- Evaluated detection performance using confidence thresholds, Intersection over Union (IoU), and visual bounding-box predictions.

## Results & Key Findings
- Achieved high localization accuracy and clean bounding-box predictions on validation images through transfer learning.
- Demonstrated significantly faster convergence compared to training a detection network from scratch.

## Technologies Used
- Python 3
- PyTorch / TensorFlow / Pre-trained Object Detection Models
- OpenCV, NumPy, Matplotlib
- Google Colab / Jupyter Notebook

## How to Run
1. Open the `.ipynb` notebook in this folder using **Google Colab** or **Jupyter Notebook**.
2. Install the required dependencies listed in the first code cell.
3. Run all cells sequentially to reproduce the training workflow and detection visualizations.
