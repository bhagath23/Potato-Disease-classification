# Potato Disease Prediction using CNN

## 📌 Overview
This project predicts potato leaf diseases using a **Convolutional Neural Network (CNN)** built with **TensorFlow/Keras**.  
It classifies images of potato leaves into different categories such as:
- **Early Blight**
- **Late Blight**
- **Healthy**

The model is trained on the **PlantVillage** dataset and achieves high accuracy in detecting diseases from leaf images.

---

## 📂 Dataset
- **Source:** [PlantVillage Dataset](https://www.kaggle.com/datasets/arjuntejaswi/plant-village)
- **Format:** Images organized into subfolders by class labels.
- **Classes:** Potato - Early Blight, Potato - Late Blight, Healthy.
- **Preprocessing:** Images resized to **256x256**, batched for training.

---

## 🛠️ Tech Stack
- **Python**
- **TensorFlow / Keras**
- **Matplotlib** for visualization
- **NumPy** for array operations
- **Google Colab** for training

---

## 🚀 Model Workflow
1. **Load Dataset** from Google Drive using `image_dataset_from_directory`
2. **Data Preprocessing**: Resize, shuffle, batch
3. **Split Dataset**: Train (80%), Validation (20%)
4. **Build CNN Model**:
   - Convolutional layers
   - MaxPooling layers
   - Dropout for regularization
   - Dense layers for classification
5. **Compile Model**: Adam optimizer, Sparse Categorical Crossentropy loss
6. **Train Model**: 50 epochs
7. **Evaluate Model**: Accuracy, loss curves
8. **Test Predictions**: Classify new images

---

## 📊 Results
- **Training Accuracy**: ~98%
- **Validation Accuracy**: ~95%
- The model generalizes well for unseen potato leaf images.

---

## 📷 Sample Predictions
The trained model can predict potato leaf conditions from an image:

---
## Future deveopment
To create a website and app where user can directly take a photo of leaf and upload to model then it will detect condition of leaf and few measures to cure disease.
