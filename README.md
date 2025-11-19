# BRAIN-TUMOUR
# Brain MRI Tumor Classification using Deep Learning

## Project Overview
This project develops a deep learning-based solution to classify brain MRI images into multiple categories based on tumor type. It leverages both a custom Convolutional Neural Network (CNN) and pretrained transfer learning models (ResNet50, MobileNet, InceptionV3, EfficientNetB0) to improve classification accuracy. The project also includes a Streamlit web application for real-time tumor type predictions.

---

## Real-Time Business Use Cases

1. **AI-Assisted Medical Diagnosis**
   - Provides radiologists with AI-powered tools for quick and accurate tumor classification.

2. **Early Detection and Patient Triage**
   - Flags high-risk MRI images for immediate specialist review to improve workflow and patient care.

3. **Research and Clinical Trials**
   - Segments patient datasets by tumor type to support research and trial recruitment.

4. **Second-Opinion AI Systems**
   - Supports telemedicine and remote diagnostics in under-resourced healthcare regions.

---

## Dataset

- **Source:** Tumour (updated)
- **Description:** Brain MRI images categorized by tumor type
- **Preprocessing:**
  - Normalization (pixel values scaled to 0–1)
  - Resized to 224x224 pixels
  - Data augmentation applied: rotation, flips, zoom, brightness adjustment

---

## Project Workflow

1. **Dataset Exploration**
   - Check categories, class distribution, image resolution
   - Visualize sample images

2. **Data Preprocessing**
   - Normalize and resize images
   - Split dataset into training, validation, and test sets

3. **Data Augmentation**
   - Increase dataset diversity and improve generalization

4. **Model Building**
   - Custom CNN with convolution, pooling, dropout, and batch normalization
   - Transfer learning using pretrained models with modified classification layers

5. **Model Training**
   - Train custom CNN and transfer learning models
   - Use callbacks like EarlyStopping and ModelCheckpoint

6. **Model Evaluation**
   - Metrics: Accuracy, Precision, Recall, F1-Score, Confusion Matrix
   - Visualize training/validation trends

7. **Model Comparison**
   - Compare performance of custom CNN vs pretrained models
   - Choose the best model for deployment

8. **Deployment**
   - Build a Streamlit web app for uploading MRI images and predicting tumor type
   - Display confidence scores and predictions

---

## Project Deliverables

1. Trained models (`.h5` files)
   - Custom CNN
   - Pretrained transfer learning models
2. Streamlit application for real-time tumor classification
3. Python scripts or notebooks for:
   - Training
   - Evaluation
   - Deployment
4. Model comparison report
5. Clean, modular, and well-commented code
6. Public GitHub repository with README
