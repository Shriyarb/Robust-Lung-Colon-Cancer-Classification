# Robust-Lung-Colon-Cancer-Classification

A deep learning-based histopathology image classification project that compares CNN, Transformer, and Hybrid CNN–Transformer architectures for lung and colon cancer classification, with a focus on model robustness under image distortions.

## Project Overview

This project explores deep learning approaches for classifying lung and colon histopathology images into five categories. It evaluates different model architectures and investigates their ability to maintain classification performance under image transformations such as rotation, blur, brightness changes, contrast changes, and Gaussian noise.

The project uses the LC25000 dataset and implements five experimental model configurations to compare classification accuracy and robustness.

## Dataset

**LC25000 – Lung and Colon Histopathological Image Dataset**

- Total images: 25,000
- Number of classes: 5
- Images per class: 5,000
- Image type: RGB histopathology images

### Classification Categories

| Category | Description |
|---|---|
| colon_aca | Colon adenocarcinoma |
| colon_n | Benign colon tissue |
| lung_aca | Lung adenocarcinoma |
| lung_n | Benign lung tissue |
| lung_scc | Lung squamous cell carcinoma |

The dataset was divided into training, validation, and testing sets using StratifiedGroupKFold to prevent related image groups from appearing across different splits.

## Models Implemented

Five experimental configurations were developed and evaluated:

1. **ResNet50:** Pretrained CNN architecture with transfer learning and fine-tuning.
2. **Swin-Tiny:** Vision Transformer architecture using shifted-window attention.
3. **Original Hybrid CNN–Transformer:** Combines CNN-based feature extraction with Transformer-based feature learning.
4. **Hyperparameter-Tuned Hybrid:** Optimized the hybrid architecture through hyperparameter tuning.
5. **Robustness-Aware Hybrid:** Further fine-tuned the hybrid model to improve performance under image distortions.

## Robustness Testing

The models were evaluated under different image transformation conditions to investigate their sensitivity to changes in input images.

Transformations included:

- Image rotation (30°, 60°, 90°, 180°)
- Gaussian blur (mild and strong)
- Brightness variations
- Contrast variations
- Gaussian noise

A total of 12 distortion conditions were used for robustness evaluation.

## Performance Evaluation

The models were evaluated using:

- Accuracy
- Precision
- Recall
- Macro F1-score
- Average robustness accuracy
- Accuracy degradation under image distortions

### Experimental Results

| Model | Clean Accuracy | Robustness Accuracy | Accuracy Drop |
|---|---:|---:|---:|
| ResNet50 | 96.79% | 94.75% | 2.04 pp |
| Swin-Tiny | 96.03% | 94.72% | 1.30 pp |
| Original Hybrid | 97.35% | 90.76% | 6.55 pp |
| Tuned Hybrid | 97.39% | 91.80% | 5.43 pp |
| Robustness-Aware Hybrid | **98.03%** | **96.88%** | **1.11 pp** |

### Key Findings

- The Robustness-Aware Hybrid achieved the highest clean accuracy of 98.03%.
- Average robustness accuracy improved from 90.76% to 96.88% compared with the original hybrid model.
- Strong blur accuracy improved from 68.45% to 95.78%.
- Gaussian noise accuracy improved from 77.12% to 96.35%.
- Average accuracy degradation was reduced by 83.05%.

## Technologies Used

- **Programming:** Python
- **Deep Learning:** PyTorch
- **Computer Vision:** OpenCV, PIL
- **Models:** ResNet50, Swin-Tiny, Hybrid CNN–Transformer
- **Data Processing:** NumPy, Pandas, Scikit-learn
- **Hyperparameter Optimization:** Optuna
- **Visualization:** Matplotlib
- **Environment:** Google Colab

## Repository Contents

```text
Robust-Lung-Colon-Cancer-Classification/
│
├── Robust-Lung-Colon-Cancer-Classification_Final.ipynb
│
└── README.md
```

## How to Run

1. Clone or download this repository.
2. Open the `.ipynb` notebook using Google Colab.
3. Obtain the LC25000 dataset and the associated image group mapping file.
4. Configure your Google Drive and Kaggle API credentials as required by the notebook.
5. Run the notebook cells sequentially to execute preprocessing, model training, evaluation, and robustness experiments.

The notebook uses Google Drive for storing datasets, model checkpoints, and experimental results. Update the project paths if your Drive folder structure differs.

## Conclusion

This project demonstrates a comparative study of CNN, Transformer, and Hybrid CNN–Transformer architectures for histopathology image classification.

The experiments show that robustness-aware fine-tuning improved both clean classification accuracy and performance under tested image distortions.

**Note:** These are experimental results on the LC25000 dataset and do not establish clinical diagnostic performance. Further validation on independent external datasets is necessary.
