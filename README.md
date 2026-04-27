# 📱 Smartphone Usage & Addiction: Behavioral User Segmentation

Proyek ini bertujuan untuk menganalisis pola perilaku pengguna smartphone dan mengelompokkan mereka ke dalam segmen perilaku spesifik menggunakan teknik **Unsupervised Learning**. Dataset ini bersumber dari Kaggle dan mencakup data perilaku harian dari 7.500 pengguna.

## 📁 Struktur Proyek
*   **data/**: Berisi dataset asli `Smartphone_Addiction.csv`.
*   **images/**: Berisi visualisasi hasil analisis (Heatmap, Scatter Plot, Elbow Method, dll).
*   **notebooks/**: File Jupyter Notebook `Smartphone_Addiction_EDA_Segmentation.ipynb` yang berisi alur lengkap coding.

## 📌 Deskripsi Analisis
Proyek ini menginvestigasi bagaimana variabel perilaku seperti durasi layar harian, frekuensi notifikasi, dan frekuensi buka aplikasi memengaruhi tingkat adiksi pengguna. Dengan menggunakan segmentasi, kita dapat mengidentifikasi kelompok pengguna mana yang paling berisiko mengalami gangguan kesehatan digital.

## 🛠️ Metodologi
1.  **Data Cleaning:** Menangani 819 *missing values* pada kolom `addiction_level` menggunakan metode *Conditional Imputation* berbasis label adiksi untuk menjaga akurasi distribusi data.
2.  **Exploratory Data Analysis (EDA):** Menganalisis korelasi antar variabel dan sebaran data perilaku pengguna.
3.  **K-Means Clustering:** Segmentasi pengguna berdasarkan fitur perilaku numerik utama.
4.  **K-Elbow Method:** Validasi jumlah cluster optimal menggunakan **Yellowbrick Visualizer**.

## 📊 Visualisasi Utama

### 1. Korelasi Variabel
![Heatmap Korelasi](images/heatmap%20korelasi.png)

*Insight: Durasi layar harian dan penggunaan media sosial memiliki hubungan linear terkuat terhadap label adiksi.*

### 2. Hubungan Screen Time & Waktu Tidur
![Grafik Scatter Plot](images/grafik%20scatter%20plot.png)

*Insight: Terdeteksi threshold adiksi di angka 8 jam penggunaan ponsel per hari.*

### 3. Penentuan Cluster Optimal (K-Elbow)
![K-Elbow Visualizer](images/kElbowVIsualizer.png)

*Insight: Secara matematis, data terbagi paling optimal ke dalam 5 kelompok perilaku.*

### 4. Hasil Segmentasi Pengguna
![Final User Segmen](images/final%20user%20segmen.png)

*Insight: Peta sebaran pengguna berdasarkan 5 profil perilaku unik yang terbentuk.*

### 5. Dampak pada Akademik/Pekerjaan
![Grafik Dampak Akademik](images/grafik%20dampak%20akademik.png)

*Insight: Perbandingan tingkat adiksi terhadap persepsi dampak negatif di kehidupan profesional/akademik.*
## 🏁 Hasil: 5 Profil Perilaku Digital
Berdasarkan hasil clustering, pengguna smartphone dikelompokkan menjadi:
1.  **Notification-Driven Users:** Terdistraksi secara konstan (Notifikasi tertinggi).
2.  **Hyper-Active Addicts:** Kelompok paling impulsif (Frekuensi buka aplikasi tertinggi).
3.  **Sleep-Deprived Intense Users:** Mengalami gangguan tidur akibat penggunaan HP yang intens.
4.  **Long-Session Binge Users:** Pengguna durasi panjang namun tetap teratur.
5.  **Moderate Distracted Users:** Pengguna kasual dengan kontrol penggunaan yang lebih baik.

## 🚀 Teknologi yang Digunakan
*   **Python** (Pandas, Numpy)
*   **Scikit-Learn** (K-Means Clustering)
*   **Matplotlib & Seaborn** (Data Visualization)
*   **Yellowbrick** (Machine Learning Diagnostics)

---
*Proyek ini dibuat sebagai bagian dari portofolio Data Analyst untuk mendemonstrasikan kemampuan pembersihan data, EDA, dan Unsupervised Learning.*
