# Blood Cell Classification using Machine Learning and Deep Learning

## 📌 Overview
This project focuses on the automatic classification of blood cell images using the **PBC dataset** (17,095 images, 8 classes).

Two complementary approaches are explored and compared:
- ⚙️ **Machine Learning** based on handcrafted feature extraction
- 🧠 **Deep Learning** using transfer learning with EfficientNetB3 and Test-Time Augmentation (TTA)

The goal is to analyse the trade-off between performance, interpretability and computational cost.

---

## 📂 Project Structure

- `notebooks/` : EDA, ML and DL experiments  
- `figures/` : evaluation plots and results  
- `images/` : dataset samples  

---

## 📊 Exploratory Data Analysis

![Sample Cells](images/sample_cells.png)

The dataset analysis highlights:
- class imbalance and distribution
- intra-class variability
- similarities between certain cell types

---

## ⚙️ Machine Learning Approach

**Feature engineering:**
- K-Means clustering (LAB color space)
- statistical descriptors
- texture features (GLCM)
- edge detection (Sobel)

**Models evaluated:**
- SVM
- XGBoost
- Stacking / Voting classifier

**Best results (Stacking):**
- Accuracy: **97.49%**
- F1-score (macro): **97.32%**
- Training time: ~20 minutes (CPU)

---

## 🧠 Deep Learning Approach

**Methodology:**
- transfer learning + fine-tuning
- EfficientNetB3 backbone
- Test-Time Augmentation (TTA ×8)

**Results:**
- Accuracy: **99.24%**
- F1-score (macro): **99.34%**
- Training time: ~3 hours (GPU T4)

---

## 📊 Results Visualization

![Confusion Matrix](figures/confusion_matrix.png)

---

## ⚖️ ML vs DL Comparison

| Criterion | Machine Learning | Deep Learning |
|----------|----------------|--------------|
| Accuracy | 97.49% | 99.24% |
| F1-score | 97.32% | 99.34% |
| Training time | 1 - 2 min (CPU) | 1 - 2h (GPU T4) |
| Interpretability | High | Low (black-box) |
| Hardware | CPU sufficient | GPU required |
| Model size | <1 MB | >40 MB |
| Inference latency | Fast | ~248 ms (TTA×8) |

---

## 🚀 How to run

```bash
pip install -r requirements.txt  # optional (dependencies also documented in notebooks)
jupyter notebook



## 👤 Author
Mohand Azeggagh
