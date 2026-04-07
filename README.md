# Skin Cancer Detection using CNN

## Problem Statement
Melanoma is one of the most dangerous types of skin cancer and can be life-threatening if not detected early. Dermatologists rely on visual inspection, which can be time-consuming and prone to error. This project aims to build an automated system to classify skin lesion images and assist in early detection.

## Objective
To build a Convolutional Neural Network (CNN) model that can accurately classify different types of skin lesions using image data.

## Dataset
The dataset consists of dermatoscopic images from the **International Skin Imaging Collaboration (ISIC)**.

- Total images: ~2350+
- Multi-class classification problem
- Classes include:
  - Actinic keratosis
  - Basal cell carcinoma
  - Dermatofibroma
  - Melanoma
  - Nevus
  - Pigmented benign keratosis
  - Seborrheic keratosis
  - Squamous cell carcinoma
  - Vascular lesion

## Approach
- Load and organize image dataset
- Perform image preprocessing:
  - Resize images
  - Normalize pixel values
- Handle class imbalance:
  - Data augmentation
  - Class rebalancing techniques
- Split dataset into training and validation sets
- Build a custom CNN model using TensorFlow/Keras
- Train the model using augmented image data
- Evaluate model performance using validation accuracy and loss

## Data Augmentation
To improve model generalization:
- Rotation
- Zoom
- Horizontal and vertical flips
- Shear transformation


## Model Architecture
The CNN model consists of:
- Convolutional layers (Conv2D)
- ReLU activation
- MaxPooling layers
- Dropout layers (to reduce overfitting)
- Flatten layer
- Fully connected Dense layers
- Softmax output layer for multi-class classification


## Tech Stack
- Python  
- TensorFlow / Keras  
- NumPy  
- Matplotlib  


## Key Insights
- Data imbalance significantly affects model performance
- Data augmentation helps improve generalization
- Deeper CNN layers capture complex image features
- Dropout reduces overfitting in training


## Results
- Successfully trained a CNN model for multi-class classification
- Achieved good validation accuracy after tuning
- Reduced overfitting using augmentation and dropout
- Model is able to distinguish between different skin lesion types


## Outcome
Developed a deep learning-based image classification model to assist in early detection of skin cancer.


## Applications
- Medical image analysis
- Early cancer detection systems
- Clinical decision support tools


## Future Improvements
- Use transfer learning (ResNet, EfficientNet)
- Improve class imbalance handling
- Hyperparameter tuning
- Deploy as a web-based diagnostic tool


## Project Structure
```text
skin-cancer-detection-cnn.ipynb
README.md
