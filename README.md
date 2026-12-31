
# Multi-CNN Ensemble Learning for Skin Image Classification

A deep learning project that explores the use of multiple Convolutional Neural Network (CNN) architectures for skin image classification. The goal is to combine the strengths of different pretrained models and investigate how ensemble learning can support more reliable image classification.

## Project Overview

This project implements a Multi-CNN approach using four different deep learning architectures:

- EfficientNetV2S
- EfficientNetB0
- DenseNet121
- ResNet50

Each architecture offers a different approach to feature extraction and image representation. By bringing these models together in an ensemble framework, the project explores the potential of combining their predictions for skin image classification.

The workflow includes image preprocessing, data augmentation, feature learning, model training, and ensemble-based prediction.

## Models Used

| Model | Description |
|---|---|
| EfficientNetV2S | An efficient CNN architecture designed for improved performance and computational efficiency. |
| EfficientNetB0 | A lightweight EfficientNet architecture suitable for image classification. |
| DenseNet121 | A densely connected CNN that encourages feature reuse. |
| ResNet50 | A residual network that uses skip connections to support deep feature learning. |

## Project Workflow

1. **Image Preprocessing:** Preparing skin images for model training and evaluation.
2. **Data Augmentation:** Applying image transformations to introduce variation into the training data.
3. **Model Training:** Training multiple CNN architectures to learn visual patterns from skin images.
4. **Ensemble Learning:** Combining model outputs to produce the final classification.
5. **Evaluation:** Assessing classification performance using relevant evaluation metrics.

## Technologies Used

- Python
- TensorFlow
- Keras
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Pillow

## Project Structure

```text
Multi-CNN-Ensemble-Learning/
│
├── multi-cnn-ensemble-learning-for-skin-image-classif.ipynb
├── best_model_1.keras
├── best_model_2.keras
├── best_model_3.keras
├── best_model_4.keras
├── requirements.txt
└── README.md
```

## Installation

Clone the repository:

```bash
git clone https://github.com/oksajid1411-coder/Multi-CNN-Ensemble-Learning-for-Skin-Image-Classification.git
```

Navigate to the project directory:

```bash
cd Multi-CNN-Ensemble-Learning-for-Skin-Image-Classification
```

Install the required dependencies:

```bash
pip install -r requirements.txt
```

## Running the Project

Open the Jupyter Notebook:

```bash
jupyter notebook multi-cnn-ensemble-learning-for-skin-image-classif.ipynb
```

You can also open the notebook using Google Colab.

## Trained Models

The repository includes four trained CNN model files in Keras format. These can be loaded using Keras for further experimentation and prediction.

## Future Improvements

- Experiment with different ensemble strategies.
- Compare individual CNN performance with ensemble performance.
- Explore additional CNN architectures.
- Improve model generalization through further experimentation.
- Evaluate performance across different datasets.

## Disclaimer

This project is developed for educational and research purposes. Its predictions should not be considered a medical diagnosis or a substitute for professional medical evaluation until it is approved by a certified doctor.

## Author

**MD. Omar Kamran Chy**

GitHub: [@oksajid1411-coder](https://github.com/oksajid1411-coder)

---

If you find this project interesting, feel free to explore the notebook and share your thoughts or suggestions.
