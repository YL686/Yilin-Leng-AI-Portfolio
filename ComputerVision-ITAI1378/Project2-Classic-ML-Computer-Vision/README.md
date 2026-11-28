# Project 2: Using Classic Machine Learning in Computer Vision (L03)

## Problem Statement
Before deep convolutional networks became standard, traditional machine learning algorithms paired with handcrafted image features formed the backbone of computer vision systems. This project explores applying classic machine learning classifiers to visual data and evaluating their effectiveness on image classification tasks.

## Approach
- Extracted and preprocessed image features (pixel intensities, histograms, and flattened feature vectors) for tabular model training.
- Trained and evaluated classic supervised learning classifiers (such as Support Vector Machines, Random Forest, or K-Nearest Neighbors) using Scikit-Learn.
- Analyzed classification performance using accuracy scores, confusion matrices, and misclassified visual examples.

## Results & Key Findings
- Demonstrated that classic ML algorithms can achieve strong baseline accuracy on structured visual datasets with low computational overhead.
- Identified limitations of handcrafted features when handling complex spatial variations compared to deep learning approaches.

## Technologies Used
- Python 3
- Scikit-Learn, OpenCV, NumPy, Pandas, Matplotlib
- Google Colab / Jupyter Notebook

## How to Run
1. Open the `.ipynb` notebook in this folder using **Google Colab** or **Jupyter Notebook**.
2. Install required libraries (`scikit-learn`, `opencv-python`, `matplotlib`).
3. Run all cells sequentially to reproduce feature extraction, model training, and evaluation metrics.
