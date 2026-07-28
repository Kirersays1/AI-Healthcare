# Healthbook

<h1 align = "center">
<br>
<img src= "docs/public/assets/healthbook.svg">
</h1>

<h4 align="center">A hybrid Network Intrusion Detection System (NIDS) written in Python.</h4>

This repo serves as a curated library of experiments, deep learning models, and data science workflows applied to healthcare. Each notebook is **self-contained** and designed to function as a technical reference for research papers, blog posts, and clinical AI demonstrations.

## Cloud-Native Execution

Most of the projects are optimized and tested on **Google Colab** or **Kaggle**.
To run a specific project, simply click the **"Open in Colab"** or **Open in Kaggle** badge in the directory below.

---

## Project Index

| Project | Description | Clinical Domain | Execution |
| :--- | :--- | :--- | :--- |
| **Hearth Failure Prediction** | Risk modeling for heart failure patients using basic statistics models (Random Forest, SVM, Logistic Regression,K-NN). | Cardiology | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/19iEvucy6xMzUP4O8np3C5FqlFqJU4USA?usp=sharing) |
| **Melanoma Skin Classification** | ResNet50 implementation for skin cancer detection in photos. | Dermatology | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](YOUR_COLAB_LINK) |
| **Alzheimer Classification** | CNN for detecting Alzherimer via MRI imaging | Neurologyy | [![Open In Kaggle](https://img.shields.io/badge/Kaggle-20BEFF?style=for-the-badge&logo=Kaggle&logoColor=white)](https://www.kaggle.com/code/everessau/alzheimer-classifier) |

---

## Notebook Workflow

Each notebook follows a standardized structure to ensure academic and technical rigor:

1. **Environment Setup:** Installation of specialized medical AI libraries (e.g., MONAI, BioPython).
2. **Data Acquisition:** Integration with public clinical repositories (PhysioNet, Kaggle, etc.).
3. **Clinical EDA:** Statistical analysis through a medical lens.
4. **Model Architecture:** Implementation of State-of-the-Art (SOTA) algorithms.
5. **Healthcare Metrics:** Evaluation focused on Sensitivity, Specificity, and F1-Score (rather than just Accuracy).

> **Disclaimer:** These notebooks are for educational and research purposes only. They are not intended for clinical diagnosis or treatment without proper regulatory validation (FDA/CE) and professional medical supervision.
