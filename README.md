
# Klasifikasi Kualitas Buah: Orange vs Grapefruit

Proyek ini bertujuan untuk membangun model klasifikasi Machine Learning guna membedakan buah Jeruk (*Orange*) dan Jeruk Bali (*Grapefruit*) berdasarkan fitur fisik dataset. Proyek ini disusun sebagai bagian dari pemenuhan tugas Ujian Tengah Semester (UTS).



## 1. Dataset
- **Sumber:** [Oranges vs. Grapefruit](https://www.kaggle.com/datasets/joshmcadams/oranges-vs-grapefruit)
- **Deskripsi:** Dataset berisi data fisik buah yang telah dilabeli, digunakan untuk melatih model klasifikasi.

## 2. Metodologi (Tahapan Pembuatan Model)

Proses pengembangan model mengikuti alur kerja *Data Science* standar:

### A. Data Preprocessing
1. **Data Loading:** Memuat dataset menggunakan `pandas`.
2. **Encoding:** Mengubah label target ('orange', 'grapefruit') menjadi data numerik (0, 1) agar dapat diproses oleh algoritma.
3. **Data Splitting:** Membagi data menjadi 80% *Training Set* (untuk melatih model) dan 20% *Test Set* (untuk evaluasi).
4. **Feature Scaling:** Menggunakan `StandardScaler` untuk menstandarisasi fitur, yang sangat penting bagi model berbasis jarak (khususnya SVM).

### B. Pemodelan (Training)
Kami membandingkan tiga algoritma berbeda:
1. **Decision Tree:** Mempelajari pola data melalui struktur pohon keputusan (*if-else rules*).
2. **Naive Bayes:** Menggunakan pendekatan probabilitas statistik (teorema Bayes) dengan asumsi independensi antar fitur.
3. **Support Vector Machine (SVM):** Mencari margin pemisah (*hyperplane*) optimal untuk membedakan kedua kelas dengan jarak maksimum.

### C. Evaluasi
Evaluasi dilakukan untuk membandingkan performa ketiga model menggunakan metrik:
- **Accuracy Score:** Persentase prediksi benar secara keseluruhan.
- **Classification Report:** Detail mengenai *Precision*, *Recall*, dan *F1-Score* untuk melihat keseimbangan model.

## 3. Hasil Evaluasi

| Model | Akurasi |

|--- Decision Tree Results ---
Accuracy: 0.9415
              precision    recall  f1-score   support

           0       0.94      0.94      0.94       988
           1       0.95      0.94      0.94      1012

    accuracy                           0.94      2000
   macro avg       0.94      0.94      0.94      2000
weighted avg       0.94      0.94      0.94      2000


--- Naive Bayes Results ---
Accuracy: 0.9200
              precision    recall  f1-score   support

           0       0.91      0.93      0.92       988
           1       0.93      0.91      0.92      1012

    accuracy                           0.92      2000
   macro avg       0.92      0.92      0.92      2000
weighted avg       0.92      0.92      0.92      2000


--- SVM Results ---
Accuracy: 0.9370
              precision    recall  f1-score   support

           0       0.93      0.95      0.94       988
           1       0.95      0.92      0.94      1012

    accuracy                           0.94      2000
   macro avg       0.94      0.94      0.94      2000
weighted avg       0.94      0.94      0.94      2000

## 4. Kesimpulan
Berdasarkan hasil eksperimen yang telah dilakukan terhadap dataset "Oranges vs. Grapefruit", berikut adalah rangkuman performa ketiga model:

| Model | Akurasi |
| :--- | :--- |
| **Decision Tree** | **94.15%** |
| SVM | 93.70% |
| Naive Bayes | 92.00% |

**Analisis Hasil:**
1. **Decision Tree** memberikan performa terbaik dengan akurasi **94.15%**. Hal ini menunjukkan bahwa dataset ini memiliki pola fitur (seperti ukuran atau berat) yang memiliki batasan (*threshold*) cukup jelas sehingga mudah dipelajari oleh model berbasis pohon keputusan.
2. **SVM** menunjukkan performa yang sangat kompetitif dengan akurasi **93.70%**. Hasil ini membuktikan bahwa terdapat pemisahan (*margin*) yang cukup baik antara kelas jeruk dan jeruk bali, sehingga SVM mampu bekerja secara optimal setelah dilakukan *feature scaling*.
3. **Naive Bayes** memiliki akurasi paling rendah di antara ketiganya (**92.00%**). Perbedaan kecil ini kemungkinan disebabkan oleh asumsi *independensi fitur* yang digunakan oleh Naive Bayes, yang mana pada kenyataannya fitur fisik buah mungkin memiliki korelasi satu sama lain.

**Kesimpulan Akhir:**
Ketiga model terbukti sangat efektif untuk mengklasifikasikan buah pada dataset ini. Namun, **Decision Tree** adalah pilihan paling efisien dan akurat untuk proyek ini karena kemampuannya dalam memahami aturan data secara langsung tanpa memerlukan komputasi sekompleks SVM atau asumsi statistik seperti Naive Bayes.
