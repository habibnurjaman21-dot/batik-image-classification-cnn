# Batik Image Classification using Hybrid CNN

## 🧩 Problem Statement
Indonesia memiliki beragam motif batik dengan karakteristik visual yang sangat mirip antar kelas. Proses identifikasi motif batik secara manual membutuhkan keahlian khusus dan berpotensi menimbulkan kesalahan klasifikasi. Oleh karena itu, diperlukan sistem klasifikasi otomatis berbasis citra yang mampu mengenali motif batik secara akurat menggunakan pendekatan Machine Learning.

---

## 🎯 Objectives
- Membangun model klasifikasi citra batik berbasis Convolutional Neural Network (CNN)
- Melakukan preprocessing dan augmentasi data untuk meningkatkan performa model
- Mengevaluasi performa model menggunakan metrik evaluasi yang sesuai

---

## 🗂 Dataset
Dataset terdiri dari citra motif batik yang disusun dalam folder berdasarkan kelas motif.

Tahapan pengolahan dataset:
- Cleaning dataset
- Resize gambar menjadi 128x128
- Normalisasi pixel
- Augmentasi data untuk menyeimbangkan jumlah data per kelas
- Split data menjadi Train, Validation, dan Test set

---

## ⚙️ Methodology
Metode yang digunakan dalam project ini meliputi:
- Image preprocessing
- Data augmentation
- Feature extraction menggunakan CNN
- Model training dan validation
- Model evaluation

---

## 🏗 Model Architecture
Model dibangun menggunakan arsitektur CNN yang terdiri dari:
- Convolutional Layer
- MaxPooling Layer
- Fully Connected Layer
- Softmax Activation

Framework:
- TensorFlow
- Keras

---

## 📊 Evaluation & Result
Evaluasi model dilakukan menggunakan:
- Training Accuracy
- Validation Accuracy
- Loss Function

Model menunjukkan peningkatan performa setelah dilakukan augmentasi data, dengan stabilitas training yang lebih baik dibandingkan tanpa augmentasi.

---

## 🛠 Tools & Technologies
- Python
- TensorFlow / Keras
- OpenCV
- NumPy
- Matplotlib
- Google Colab

---

## 🚀 How to Run
1. Upload dataset ke Google Drive
2. Mount Google Drive di Google Colab
3. Jalankan seluruh cell notebook
4. Model akan dilatih dan dievaluasi secara otomatis

---

## 🔮 Future Improvements
- Menggunakan arsitektur CNN yang lebih kompleks (ResNet, MobileNet)
- Menambahkan teknik transfer learning
- Meningkatkan ukuran dataset
- Melakukan hyperparameter tuning