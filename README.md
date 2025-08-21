# Lung Cancer Detection using U-Net, CNN, and SVM  

## Project Overview  
This project presents a **deep learning-based framework** for the **detection of lung cancer** from **CT scan images**. It integrates **U-Net** for lung segmentation, **CNN** for spatial feature extraction, and **SVM** for binary classification. A **Streamlit web application** is also developed to provide a user-friendly interface for uploading CT scans and obtaining instant predictions of **Cancer** or **No Cancer**.  

---

## Methodology  
1. **Data Preprocessing**  
   - Resized all CT scan images to `256×256`.  
   - Normalized pixel values to `[0–1]`.  
   - Applied **data augmentation** (rotation, flipping, zooming).  

2. **Lung Segmentation (U-Net)**  
   - U-Net model isolates the lung region from CT scans.  

3. **Feature Extraction (CNN)**  
   - CNN extracts deep spatial features from segmented lung images.  

4. **Classification (SVM)**  
   - Features passed to **Support Vector Machine (SVM)** for binary classification:  
     - **Cancer Detected**  
     - **No Cancer**  

5. **Deployment (Streamlit App)**  
   - Upload CT scan → Model processes → Predicts **Cancer / No Cancer** in real time.  

<img width="1467" height="670" alt="image" src="https://github.com/user-attachments/assets/57dda32f-b8aa-4f40-9edd-014afa5f4757" />

---

## Results  
- Achieved robust segmentation of lung regions.  
- CNN-SVM hybrid improved classification accuracy.  
- Evaluation metrics: **Dice Coefficient, Accuracy, AUC-ROC**.  
- Streamlit app enables real-time and accessible predictions.  

---

## Features  
- Automated **lung segmentation** using U-Net.  
- **Hybrid CNN-SVM** for improved accuracy.  
- **Streamlit app** for real-time user interaction.  
- Helps radiologists and healthcare professionals in **early lung cancer detection**.  

---

## Dataset  
- Primary dataset obtained via shared repositories.  
- Public alternative: **LIDC-IDRI Dataset** from [The Cancer Imaging Archive (TCIA)](https://www.cancerimagingarchive.net/collection/lidc-idri/).  

---

## Future Enhancements  
- Integration of **transformer-based models** for better accuracy.  
- Multi-class classification (stages of cancer).  
- Deployment on **cloud platforms** for scalability.  

---

## Streamlit App Snapshots

<img width="759" height="565" alt="image" src="https://github.com/user-attachments/assets/e8a3f101-5ca0-4ad2-b6f8-b9eaf66f9b92" />

<img width="588" height="369" alt="image" src="https://github.com/user-attachments/assets/8b50b75e-582f-49df-8047-81fe7ced9567" />

<img width="588" height="367" alt="image" src="https://github.com/user-attachments/assets/863a3114-7e05-4ae6-84ec-4bb43c91a3e9" />

