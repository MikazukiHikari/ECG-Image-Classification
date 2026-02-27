# ECG Image Classification Using Transfer Learning

## Project Overview
This project focuses on ECG (Electrocardiogram) image classification using deep learning.  
The ECG dataset is split into training, validation, and testing sets, converted into grayscale images, and trained using transfer learning with a CNN model.


## Dataset Preparation

- ECG signals converted into grayscale images
- Dataset split ratio:
  - Train : Validation : Test = 8 : 1 : 1
- Image resized to 180 × 180
- Total classes: 11


## Model Architecture

Transfer Learning using Xception (pretrained on ImageNet)

Structure:

ECG Image  
→ Xception Base Model  
→ Dense Layer (ReLU)  
→ Softmax Output (11 classes)


## Experiments

The following parameters were tested:

- Optimizers:
  - Adam
  - RMSprop
  - SGD
- Learning Rates:
  - 0.01
  - 0.001
  - 0.0001
- Trainable vs Frozen Layers
- Data Augmentation


## Results

- Best accuracy ≈ 86%
- Adam and RMSprop performed best
- Small learning rate (≤ 0.001) improved stability
- Freezing pretrained weights significantly reduced performance
- Standard data augmentation decreased performance in some cases


## Evaluation Methods

- Accuracy & Loss curves
- Confusion Matrix
- Classification Report


## Key Findings

- Fine-tuning is necessary for ECG image classification
- Learning rate has a strong impact on performance
- Not all image augmentation techniques are suitable for structured medical signals


## Technologies Used

- Python
- TensorFlow / Keras
- OpenCV
- Matplotlib
- Scikit-learn


## Conclusion

Transfer learning with proper fine-tuning and optimizer selection can effectively classify ECG images, achieving up to 86% accuracy.