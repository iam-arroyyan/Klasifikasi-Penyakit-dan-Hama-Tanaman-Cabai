# Klasifikasi Penyakit dan Hama Tanaman Cabai 🌶️🦠

Proyek ini adalah sistem **Machine Learning** yang dikembangkan untuk mendeteksi dan mengklasifikasikan secara *multi-label* berbagai jenis penyakit serta hama pada tanaman cabai. Model dibangun menggunakan algoritma **Decision Tree** dan **K-Nearest Neighbor (KNN)** berdasarkan ekstraksi fitur citra daun.

Proyek ini dirancang untuk memberikan solusi deteksi dini yang akurat terhadap masalah kesehatan tanaman cabai untuk penanganan yang lebih efektif dan minimalisasi kerugian hasil panen.

## 🚀 Pendekatan & Fitur Utama
* **Multi-Label Classification:** Sistem ini mampu mengenali lebih dari satu jenis penyakit/hama dalam satu gambar (misalnya, mendeteksi keberadaan *Yellowish* sekaligus *Leaf-spot* secara bersamaan).
* **Ekstraksi Fitur Citra:** Memproses gambar menjadi nilai fitur numerik piksel RGB (Red, Green, Blue) setelah melalui tahap standarisasi ukuran (resize).
* **Perbandingan Algoritma:** Melatih, membandingkan, dan mengevaluasi kinerja dua model Machine Learning klasik: **Decision Tree Classifier** dan **KNeighbors Classifier**.
* **Analisis Distribusi (Imbalanced Data):** Menyertakan analisis statistik dan visualisasi menggunakan grafik batang untuk mengidentifikasi ketidakseimbangan dataset (*imbalanced data*) sebelum proses pelatihan.

## 📊 Dataset
Dataset bersumber dari platform **Roboflow Universe** (*Deteksi Penyakit dan Hama pada Tanaman Cabai v5*).
* **Total Data:** 756 Gambar (Telah di-resize secara bawaan ke 640x640 menggunakan metode *stretch*).
* **Pembagian Default:** *Training Set* (91%), *Validation Set* (4%), *Testing Set* (4%).
* **Distribusi Kelas/Label:** Dataset memiliki 6 kolom label numerik (0 hingga 5), yang merepresentasikan berbagai kondisi seperti *Healthy*, *Spider Mites*, *Leaf Curl Virus*, *Aphids*, *Yellowish*, dan *Leaf Spot*.

## 🛠️ Tech Stack & Libraries
Proyek pengolahan data dan klasifikasi ini dibangun menggunakan ekosistem Data Science Python:

![Python](https://img.shields.io/badge/Python-000000?style=for-the-badge&logo=python&logoColor=white)
![Scikit-Learn](https://img.shields.io/badge/Scikit_Learn-000000?style=for-the-badge&logo=scikitlearn&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-000000?style=for-the-badge&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/Numpy-000000?style=for-the-badge&logo=numpy&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-000000?style=for-the-badge)

**Library utama yang digunakan:** `scikit-learn`, `pandas`, `numpy`, `matplotlib.pyplot`, dan `PIL` (Pillow).

## 📂 Struktur Proyek
```text
Klasifikasi-Penyakit-dan-Hama-Tanaman-Cabai/
├── tanaman cabai.v5i.multiclass/           # Folder Dataset (Gambar & Anotasi)
│   ├── train/
│   │   ├── _classes.csv                    # File anotasi multi-label
│   │   └── ... (file gambar daun cabai .jpg)
│   └── ...
├── TUBES_SISTEM_CERDAS_KELOMPOK_NEXT_LEVEL.ipynb  # Source code & Analisis (Jupyter Notebook)
└── README.md
