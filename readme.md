```markdown
# Mars Frost Detection — Image Classification

Detect seasonal **frost** on the Martian surface by classifying HiRISE sub-frame image tiles into **frost** (1) vs **background** (0). This repo contains the training/evaluation notebook and (optional) preprocessing utilities.

---
Project Structure

```
project_root/
├── data/
│   ├── train_source_images.txt          # Training split image IDs
│   ├── val_source_images.txt            # Validation split image IDs
│   ├── test_source_images.txt           # Test split image IDs
│   └── data/
│       ├── ESP_xxxxxx_xxxxxx/           # One sub-frame folder
│       │   ├── frost/                   # Positive samples (label = 1)
│       │   └── background/              # Negative samples (label = 0)
│       └── ...
│
├── mars-frost-classification.ipynb      # Main training & evaluation notebook
├── dataPreprocessingNotebook.ipynb      # Optional dataset preprocessing
└── README.md
```

---

## Label Definition

- `background` → **0**  
- `frost` → **1**

Labels are inferred from folder names automatically (no manual relabeling required).

---

## ▶️ How to Run

1. Place your dataset as shown in **Project Structure**.  
2. Open **`mars-frost-classification.ipynb`** in Jupyter (or VS Code / PyCharm).  
3. Run all cells top-to-bottom.  
4. The notebook will:
   - Load datasets from split lists
   - Normalize / augment images
   - Train a CNN classifier
   - Report metrics (Accuracy, Precision, Recall, F1)
   - Plot confusion matrix and sample predictions

---

## Output

- Training accuracy / loss curves  
- Confusion matrix visualization  
- Precision / Recall / F1-score report  
- Example predictions (frost vs background)  
- *(Optional)* saved model weights

---