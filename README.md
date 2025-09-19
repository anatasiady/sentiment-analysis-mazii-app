# Analisis Sentimen Ulasan Pengguna Aplikasi Mazii di Google Play Store

*Sentiment Analysis of Mazii App User Reviews on Google Play Store*

Proyek ini merupakan analisis sentimen terhadap ulasan pengguna aplikasi pembelajaran bahasa Jepang, Mazii, yang tersedia di Google Play Store. Penelitian ini bertujuan untuk mengklasifikasikan sentimen ulasan ke dalam kategori **positif** dan **negatif** menggunakan algoritma **K-Nearest Neighbors (KNN)**.

## Publikasi Ilmiah

Hasil penelitian ini telah dipublikasikan dalam jurnal. Anda dapat menemukan artikel lengkapnya pada tautan berikut:
[Jurnal Nasional Komputasi dan Teknologi Informasi (JNKTI)](https://ojs.serambimekkah.ac.id/jnkti/article/view/9444)

## Metodologi Proyek

Alur kerja yang diterapkan dalam proyek ini meliputi beberapa tahapan utama:

1.  **Pengumpulan Data:** Melakukan *web scraping* terhadap 1500 ulasan pengguna aplikasi Mazii di Google Play Store.
2.  **Pra-pemrosesan Teks:** Menerapkan **lemmatization**, *stopword removal*, *tokenization*, *case folding*, dan *cleaning* untuk membersihkan 1265 ulasan unik.
3.  **Pelabelan Sentimen:** Memberikan label sentimen secara otomatis (**positif** dan **negatif**) pada data menggunakan lexicon **VADER**.
4.  **Ekstraksi Fitur:** Menggunakan metode **TF-IDF (Term Frequency-Inverse Document Frequency)** untuk mengubah teks menjadi representasi numerik.
5.  **Penanganan *Imbalanced Data*:** Menerapkan teknik **SMOTE (Synthetic Minority Over-sampling Technique)** pada data latih untuk menyeimbangkan distribusi kelas sentimen.
6.  **Pelatihan dan Evaluasi Model:** Melatih model **K-Nearest Neighbors** dan mengevaluasi kinerjanya menggunakan *confusion matrix*.

## Hasil Analisis

* **Akurasi Model KNN:** 68%
* **Precision Rata-rata:** 72%
* **Recall Rata-rata:** 76%
* **Nilai K Terbaik:** $k=1$

## File di Repositori Ini

* `Analisis_Sentimen_Mazii.ipynb`: Notebook Jupyter yang berisi seluruh kode dan tahapan analisis sentimen.
* `requirements.txt`: Daftar semua pustaka Python yang diperlukan untuk menjalankan proyek.
* `.gitignore`: File untuk mengabaikan file dan folder yang tidak relevan di Git.
* `README.md`: File ini.