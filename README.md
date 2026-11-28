# Yilin-Leng-AI-Portfolio

Hi, I'm **Yilin Leng**, a **Computer Science** student at Houston Community College. This repository documents my end-to-end coursework, technical experiments, and model evaluations in **Computer Vision, Machine Learning, and Multimodal AI**.

Rather than treating AI models as black boxes, my work emphasizes understanding how different algorithms behave under real constraints—comparing decision boundaries in classical machine learning, fine-tuning pre-trained object detectors, and systematically auditing where modern Vision-Language Models (VLMs) succeed or hallucinate.

---

## Featured Projects (`ITAI 1378 - Computer Vision`)

### 1. [Object Detection using Transfer Learning (L06)](./ComputerVision-ITAI1378/Project1-Object-Detection-Transfer-Learning)
- **Objective:** Build an accurate object detection pipeline without training a deep convolutional network from scratch, leveraging transfer learning to adapt pre-trained weights to specific visual targets.
- **Methodology:**
  - Prepared and formatted labeled image datasets along with bounding-box ground truth coordinates.
  - Loaded a pre-trained object detection backbone, adapted the detection head for target classes, and configured training hyperparameters and data augmentation.
  - Evaluated detection quality using confidence score thresholds, **Intersection over Union (IoU)**, and visual bounding-box overlays on validation images.
- **Key Outcomes:** Achieved clean, high-confidence object localization with significantly faster convergence and lower compute overhead compared to training from random initialization.

### 2. [Using Classic Machine Learning in Computer Vision (L03)](./ComputerVision-ITAI1378/Project2-Classic-ML-Computer-Vision)
- **Objective:** Investigate how classical supervised learning algorithms perform on multi-class image classification when trained directly on flattened pixel features, and analyze how kernel geometry and regularization affect generalization.
- **Methodology:**
  - Preprocessed raw image arrays into flattened feature vectors and trained **Support Vector Machine (SVM)** classifiers across three kernel functions: **Linear**, **Polynomial**, and **RBF (Radial Basis Function)**.
  - Analyzed the regularization hyperparameter **`C`**, contrasting how lower `C` values enforce a wider, smoother margin to prevent overfitting while higher `C` values tightly fit individual training points.
  - Tracked per-class precision, recall, and **F1-scores** alongside overall test accuracy.
- **Key Outcomes:**
  - Overall accuracy progressed from **54.7%** (Linear) to **65.5%** (Polynomial) and **67.3%** (RBF), confirming that non-linear decision boundaries handle high-dimensional pixel variations far better than linear hyperplanes.
  - Structurally distinct classes like **ships** improved from **0.67 to 0.82 F1-score** under the RBF kernel, whereas visually complex classes (such as **cats and dogs**) remained challenging due to raw pixel sensitivity to lighting and spatial shifts—highlighting the value of dedicated spatial feature extractors like **HOG** or **LBP**.

### 3. [Visual Language Models & Hallucination Audit (L08)](./ComputerVision-ITAI1378/Project3-Visual-Language-Models)
- **Objective:** Evaluate the perceptual boundaries, structured data comprehension, and failure modes of modern Vision-Language Models (VLMs) across custom drawings, charts, and adversarial prompts.
- **Methodology:**
  - Tested how patch-grid tokenization affects fine-grained visual recognition (comparing coarse summary-level grids against finer detail-preserving grids).
  - Audited VLM outputs across multiple tasks: generating alt-text descriptions, extracting numerical trends from line/bar charts, verifying receipt text, and probing hallucination behavior with abstract or misleading questions.
- **Key Outcomes:**
  - Documented specific perceptual failure modes—for example, misidentifying a hand-drawn cartoon dog as a *"Bear face"*, misreading directional sales trends on a chart despite extracting isolated data points (e.g., `140`), and fabricating plausible-sounding names or numbers when pressed with unanswerable prompts.
  - Demonstrated why structured error auditing and prompt constraints are essential before deploying VLMs in production workflows.

---

## Technical Skills & Tools
- **Programming Languages:** Python, C++
- **Computer Vision & Multimodal AI:** Transfer Learning Object Detection, Vision-Language Models (VLMs), Patch-Grid & Hallucination Auditing, OpenCV, PIL
- **Machine Learning & Data Science:** Scikit-Learn (SVC, Linear/Polynomial/RBF Kernels, Classification Metrics), NumPy, Pandas, Matplotlib
- **Development Environment:** Jupyter Notebook, Google Colab, Visual Studio, Git & GitHub

## Repository Structure
```text
Yilin-Leng-AI-Portfolio/
├── README.md
└── ComputerVision-ITAI1378/
    ├── Project1-Object-Detection-Transfer-Learning/   # L06: Transfer Learning Object Detection
    ├── Project2-Classic-ML-Computer-Vision/           # L03: SVM Kernel & Regularization Benchmark
    └── Project3-Visual-Language-Models/               # L08: VLM Patch-Grid & Hallucination Audit
```

## Contact
- **Email:** lengyilin1234@gmail.com
- **GitHub:** [YL686/Yilin-Leng-AI-Portfolio](https://github.com/YL686/Yilin-Leng-AI-Portfolio)
