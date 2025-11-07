# Mars Frost Detection - Image Classification Project

This project detects seasonal **frost** on the Martian surface by classifying HiRISE sub-frame image tiles into two categories: **frost** and **background**. The objective is to train a binary image classifier capable of identifying frost presence patterns.

---

## Project Structure

project_root/
├── data/
│   ├── train_source_images.txt          # Training split image IDs
│   ├── val_source_images.txt            # Validation split image IDs
│   ├── test_source_images.txt           # Test split image IDs
│   └── data/
│       ├── ESP_xxxxxx_xxxxxx/           # Each sub-frame folder
│       │   ├── frost/                   # Positive samples (label = 1)
│       │   └── background/              # Negative samples (label = 0)
│       └── ...
│
├── mars-frost-classification.ipynb      # Main training & evaluation pipeline
├── dataPreprocessingNotebook.ipynb      # Optional dataset preprocessing
└── README.md                            # Documentation

---

## Label Definition

Folder Name → Label  
background → 0  
frost → 1
---

## How to Run
1. Place your dataset in the folder format shown above.
2. Open **mars-frost-classification.ipynb** in Jupyter.
3. Run all cells top-to-bottom.
4. The notebook will:
   - Load datasets from split lists
   - Normalize and augment images
   - Train a neural network classifier
   - Compute metrics (accuracy, precision, recall, F1)
   - Display confusion matrix and prediction examples

---

## Output
- Training accuracy and loss curves
- Confusion matrix visualization
- Precision, Recall, F1-score report
- Sample frost vs background prediction overlays
---