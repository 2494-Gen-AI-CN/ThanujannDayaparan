# Plant Disease Classification Using CNNs

## Overview

Crop diseases can significantly impact agricultural productivity and crop yields. Early identification is important because it allows farmers to take action before infections spread and cause further damage.

This project uses a Convolutional Neural Network (CNN) built with TensorFlow and Keras to classify images of potato and tomato leaves into **13 categories**, including healthy leaves and leaves affected by different diseases.

The goal is to explore how deep learning can identify visual patterns in leaf images and use those patterns to predict potential crop diseases. This could serve as an initial screening tool for farmers and agricultural professionals.

## Dataset

**Source:** [PlantVillage – TensorFlow Datasets](https://www.tensorflow.org/datasets/catalog/plant_village)

The original PlantVillage dataset contains 54,303 images across 38 categories. This project uses a subset of 13 potato and tomato categories.

To keep training manageable, the dataset was capped at a maximum of 1,000 images per category, resulting in **11,477 images**.

### Selected Categories

- **Potato:** Early Blight, Healthy, Late Blight
- **Tomato:** Bacterial Spot, Early Blight, Healthy, Late Blight, Leaf Mold, Septoria Leaf Spot, Spider Mites, Target Spot, Tomato Mosaic Virus, Tomato Yellow Leaf Curl Virus

## Model Architecture

- Three convolutional layers with ReLU activation to extract visual features.
- Max pooling layers to reduce spatial dimensions.
- A Flatten layer to convert extracted features into a one-dimensional representation.
- A Dense layer with 64 neurons and ReLU activation.
- A final Dense layer with 13 neurons and softmax activation for multi-class classification.

### Training Configuration

| Setting | Value |
|---|---|
| Optimizer | Adam |
| Loss Function | Sparse Categorical Crossentropy |
| Metric | Accuracy |
| Maximum Epochs | 20 |
| Batch Size | 32 |

## Model Improvement

The baseline model showed signs of overfitting: training performance continued to improve while validation performance began to plateau.

To address this, **Early Stopping** was introduced. It monitored validation loss with a patience of 5 epochs and restored the model weights from the epoch with the lowest validation loss.

## Results

The improved model performed better than the baseline on the validation set.

### Validation Results

| Metric | Baseline CNN | Improved CNN |
|---|---:|---:|
| Validation Loss | 0.7410 | **0.4695** |
| Validation Accuracy | 81.33% | **84.92%** |
| Epochs | 20 | 18 |

The improved model was selected for the final test evaluation.

### Final Test Results

| Metric | Result |
|---|---:|
| Test Accuracy | **85.58%** |
| Test Loss | **0.4356** |

The model performed well on visually distinct categories but had more difficulty distinguishing between diseases with similar visual symptoms. Tomato Septoria Leaf Spot and Potato Late Blight were among the more challenging categories in the baseline error analysis.

## Limitations and Future Improvements

- The model only recognizes the 13 selected potato and tomato categories.
- Resizing images to 64 × 64 may remove smaller visual details that help distinguish diseases.
- Some diseases have similar visual symptoms, which can lead to incorrect predictions.
- The model was trained on PlantVillage images and may not perform as well on real-world photographs with different lighting, backgrounds, and image quality.

Possible future improvements:

- Increasing image resolution.
- Applying data augmentation to improve generalization.
- Experimenting with transfer learning using a pretrained image classification model.

## How to Run

1. Open the notebook in Google Colab.
2. Select **Runtime → Run all**.
