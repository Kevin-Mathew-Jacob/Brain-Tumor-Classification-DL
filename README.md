##  PROJECT: Brain Tumor MRI Classification via Custom CNN and ResNet50

This repository contains an end-to-end deep learning framework built using TensorFlow and Keras to classify structural brain MRI scans into binary clinical outcomes (Tumor Present vs. Healthy Tissue).

##  Empirical Performance Summary
The models were trained using an automated image preprocessing pipeline ($256 \times 256 \times 3$ resizing and $1/255$ normalization) with a 20% training validation split.


| Evaluation Metric | Custom CNN Model | Pretrained ResNet50 | Better Model | Clinical Observation |
| :--- | :---: | :---: | :---: | :--- |
| **Accuracy** | 0.7000 | 0.7400 | ResNet50 | Higher overall correctness |
| **Precision** | 0.6744 | 0.7073 | ResNet50 | Reduced false-alarm rates |
| **Recall (Sensitivity)** | 0.9667 | 0.9667 | Equal | Strong tumor detection safety |
| **F1-Score** | 0.7945 | 0.8169 | ResNet50 | Better precision-recall balance |

###  Key Project Takeaways
1. **Clinical Diagnostic Safety:** Both frameworks achieved an exceptional recall of **96.67%**, which drastically minimizes dangerous false negatives in medical diagnostics.
2. **Transfer Learning Efficiency:** The pre-trained ResNet50 architecture outperformed the custom model baseline across accuracy and precision due to robust feature representations learned on the large-scale ImageNet dataset.

##  Tech Stack & Ecosystem
- **Core Language:** Python 3
- **Deep Learning Libraries:** TensorFlow, Keras, Scikit-Learn
- **Visualization:** Matplotlib, Numpy
- **Environment:** Google Colab Cloud Instance

**Author:** Kevin Mathew Jacob  
**Coursework:** Artificial Intelligence and Deep Learning (COMP 20037)
