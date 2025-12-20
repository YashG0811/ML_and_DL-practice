# Project 2: CIFAR-10 Image Classification (VGG16 Transfer Learning)

This project achieves high performance image classification on the CIFAR-10 dataset by using the **VGG16** architecture.

## Project Goal
The objective was to classify 60,000 color images into 10 distinct classes using Transfer Learning to overcome the limitations of training deep networks from scratch on small datasets.

## Optimization Pipeline (The Road to 83%)
This project involved a multi-stage optimization process to move from a standard pre-trained model to a high-accuracy classifier:

1. **Initial Phase (Frozen Base):** Used VGG16 pre-trained on ImageNet as a feature extractor.
2. **Regularization:** Implemented **Data Augmentation** (Horizontal Flips, Rotations) and **Dropout (0.3)** to prevent overfitting and bridge the gap between training and validation scores.
3. **Fine-Tuning:** Unfroze the final convolutional block (**Block 5**) of VGG16 and re-trained with a learning rate of `1e-5`. This allowed the model to adapt its complex feature detectors to the specific textures of CIFAR-10 images.

## Final Performance Results
The model demonstrates excellent generalization with minimal variance between training and testing:

| **Training Accuracy** | 85% |
| **Validation Accuracy** | 84% |
| **Test Accuracy** | **83%** |

## Technical Stack
* **Architecture:** VGG16 (Transfer Learning)
* **Framework:** TensorFlow / Keras
* **Optimizers:** Adam (with Learning Rate Scheduling)
* **Pre-processing:** Image resizing to 48x48 and normalization.

## Files in this Folder
* `CIFAR10_VGG16.ipynb`: Complete documented pipeline from data loading to fine-tuning.
* `cifar10_vgg_model.keras`: Pre-trained weights due to large size, hosted externally. [Click Here](../dl_models/README.md).
 
