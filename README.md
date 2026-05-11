# 🌿 AI Plant Disease Detection

### Overview
This project uses Deep Learning and Computer Vision to identify plant diseases from images of leaves. It is designed to help detect issues like Late Blight or Target Spot early.

### Technology Used
* **Language:** Python
* **Framework:** TensorFlow / Keras
* **Model Architecture:** MobileNetV2 (Transfer Learning)
* **Dataset:** PlantVillage

### How it Works
1. **Data Prep:** Ingests images of healthy and diseased leaves, resizing them to 224x224 pixels.
2. **Transfer Learning:** Utilizes Google's pre-trained MobileNetV2 model, freezing the base layers to retain edge-detection capabilities, and attaches a custom dense layer for disease classification.
3. **Training:** Trained using the Adam optimizer, achieving over 97% accuracy in just 5 epochs.

### Files in this Repository
* `Plant_Disease_Detector.ipynb`: The complete Python code for data processing, training, and testing.
* `plant_robot.h5`: The fully trained model weights, ready to be deployed.
