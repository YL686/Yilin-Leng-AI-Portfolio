# Project 3: Visual Language Models (VLMs) (L08)

## Problem Statement
Modern multimodal AI systems bridge computer vision and natural language processing to reason about images using text prompts. This project explores how Visual Language Models (VLMs) interpret visual scenes, answer image-grounded questions, and generate descriptive captions.

## Approach
- Loaded a pre-trained Visual Language Model pipeline in Python to process paired image and text inputs.
- Tested zero-shot visual question answering (VQA), image captioning, and multi-step visual reasoning prompts.
- Analyzed model responses across varying image contexts and prompt formulations.

## Results & Key Findings
- Demonstrated strong zero-shot multimodal understanding across diverse visual scenes without task-specific fine-tuning.
- Observed how prompt specificity significantly improves factual accuracy and reduces visual hallucination.

## Technologies Used
- Python 3
- Pre-trained Vision-Language Transformers, PyTorch, PIL / OpenCV
- Google Colab / Jupyter Notebook

## How to Run
1. Open the `.ipynb` notebook in this folder using **Google Colab** or **Jupyter Notebook**.
2. Install required dependencies listed in the notebook.
3. Run all cells sequentially to reproduce the visual reasoning outputs.
