Camera-Based Automated Beach Sand Grain Size Mapping System
Using Artificial Intelligence and IoT Integration


PROJECT OVERVIEW
----------------
This project presents a portable AI + IoT-based system for automatic beach sand grain size classification using camera images and machine learning. The system estimates grain categories (Fine, Medium, Coarse) in real time and records the GPS location of each sample using an embedded device.

The best-performing model is a Vision Transformer (ViT) + XGBoost ensemble, deployed on a Raspberry Pi system for on-device inference.


PROBLEM STATEMENT
-----------------
Traditional sand grain size analysis requires:
- Field sampling
- Laboratory sieving
- Skilled personnel
- Long processing time

This project eliminates laboratory dependency by enabling:
- Camera-based grain classification
- Real-time inference
- Portable deployment
- GPS-based mapping


KEY FEATURES
------------
- AI-based grain size classification
- Edge deployment on Raspberry Pi
- Real-time inference (~270 ms per sample)
- GPS integration for geo tagging
- Mobile app data visualization
- Works in real beach environments
- Low-cost and scalable


MODELS IMPLEMENTED
------------------
The following models were evaluated:

Support Vector Machine (SVM)       : 80.66%
Custom CNN                         : 86.83%
ResNet50                           : 85.33%
CNN + XGBoost                      : 86.46%
Vision Transformer + XGBoost       : 97.00% (Best)


GRAIN SIZE CLASSIFICATION RULES
-------------------------------
Grain classes are based on computed D50 (median diameter):

Fine Sand     : D50 < 0.2 mm
Medium Sand   : 0.2 mm ≤ D50 < 0.6 mm
Coarse Sand   : D50 ≥ 0.6 mm


DATASET DESCRIPTION
-------------------
- Sand images matched with CSV granulometric files
- Each CSV contains:
  - Particle diameter (mm)
  - Finer percentage
- D-values computed:
  D10, D30, D50, D60
- Augmented dataset size: 1500 images
- Field samples tested: 75


HARDWARE SETUP
--------------
Raspberry Pi 4
Pi Camera Module
NEO-6M GPS Receiver
LiFePO4 Battery
Push Button
Mobile Application Interface


SYSTEM WORKFLOW
---------------
1. Capture sand image
2. Read GPS location
3. Extract ViT features
4. Classify using XGBoost
5. Store results with coordinates
6. Transmit to mobile app
7. Display on map


PERFORMANCE RESULTS
-------------------
Offline Accuracy: 97.00%
Field Accuracy:   94.1%

INFERENCE TIME ON RASPBERRY PI
------------------------------
Image Capture    : ~55 ms
ViT Inference    : ~210 ms
XGBoost          : ~5 ms
Total Inference  : ~270 ms


GPS PERFORMANCE
---------------
Location Accuracy: 2.5 – 4 meters


BATTERY PERFORMANCE
-------------------
Battery life: ~3.5 hours continuous
Predictions per charge: ~600–700


AUTHOR DETAILS
--------------
Harsh Kumar
Department of Computer Science
Akal University, Punjab, India

Email: mr.goyal280904@gmail.com


LICENSE
-------
This project is intended for academic and research use only.
For commercial use, contact the author.


FUTURE WORK
-----------
- Lightweight transformer models
- Moisture compensation through IR sensing
- Cloud-based GIS mapping
- Region-specific training
- Grain category expansion (silt, gravel, mixed sediments)
- Optimization via quantization and pruning
