<<<<<<< HEAD
# Analisis Sentimen Publik iPhone 17: Logistic Regression vs Fine-Tuning IndoBERT

![Python](https://img.shields.io/badge/Python-3.10+-blue)
![Transformers](https://img.shields.io/badge/HuggingFace-Transformers-yellow)
![scikit-learn](https://img.shields.io/badge/scikit--learn-1.6-orange)
![Streamlit](https://img.shields.io/badge/Dashboard-Streamlit-red)

Proyek klasifikasi sentimen (positif / negatif / netral) terhadap **3.431 komentar YouTube berbahasa Indonesia**
pada video review iPhone 17 dari kanal Gadgetin. Proyek ini membandingkan **model machine learning tradisional
(TF-IDF + Logistic Regression dkk.)** dengan **fine-tuning IndoBERT** menggunakan kerangka kerja **CRISP-DM**.

**Demo dashboard:** https://sentimentiphone17.streamlit.app/

---

## Ringkasan Hasil

> Pada dataset berukuran kecil (~3 ribu komentar), **TF-IDF + Logistic Regression mengungguli IndoBERT-large**
> pada validation set yang sama.

| Model | Accuracy | Macro F1 |
|-------|:--------:|:--------:|
| **TF-IDF + Logistic Regression** | **0,7102** | **0,7104** |
| IndoBERT-large-p1 (fine-tuned) | 0,6502 | 0,6440 |

Beberapa temuan lain:

- **SMOTE** menaikkan akurasi Logistic Regression dari 0,71 ke 0,78 dan Naive Bayes dari 0,59 ke 0,71,
  terutama karena recall kelas minoritas (positif & negatif) membaik.
- Decision Tree tertinggi sebelum SMOTE (0,80), tetapi hampir sama dengan Logistic Regression setelah SMOTE (0,78).
- Kombinasi IndoBERT + fallback ke Logistic Regression untuk prediksi ber-confidence rendah (threshold 0,55)
  **tidak memberi peningkatan berarti** (Macro F1 0,644).

![Akurasi sebelum vs sesudah SMOTE](assets/akurasi_sebelum_sesudah_smote.png)

---

## Latar Belakang

Peluncuran iPhone 17 memicu banyak reaksi publik. Analisis sentimen pada komentar YouTube membantu tim
marketing dan produk memahami persepsi masyarakat secara otomatis, tanpa membaca ribuan komentar satu per satu.

## Dataset

| Item | Detail |
|------|--------|
| Sumber | Komentar & balasan video YouTube Gadgetin: *"AKHIRNYA, APPLE! iPhone 17 kali ini bikin senyum2..."* |
| Cara pengambilan | YouTube Data API v3 (fungsi `video_comments()`) |
| Jumlah mentah | 3.431 komentar |
| Setelah hapus duplikat | 3.359 |
| Dataset model tradisional | 3.278 (setelah stemming, stopword, dan pembersihan kata) |
| Dataset IndoBERT | 3.328 (2.662 train / 666 validation) |
| Pelabelan | Berbasis leksikon **InSet** (skor = jumlah kata positif - jumlah kata negatif) |

Distribusi label (model tradisional): Netral 1.667, Positif 945, Negatif 666.

![Distribusi label](assets/distribusi_label.png)

Data mentah tidak disertakan di repo ini. Lihat [`data/README.md`](data/README.md).

## Metodologi (CRISP-DM)

1. **Business Understanding**: memetakan persepsi publik terhadap iPhone 17.
2. **Data Understanding**: crawling komentar, eksplorasi awal (word cloud, frekuensi kata).
3. **Data Preparation**
   - *Pipeline tradisional*: hapus duplikat, hapus emoji/simbol/angka/URL/username, case folding,
     normalisasi kata tidak baku, tokenisasi, stopword removal (NLTK), stemming (Sastrawi).
   - *Pipeline IndoBERT*: cleaning ringan tanpa stemming dan stopword removal supaya konteks kalimat tetap utuh.
4. **Modelling**
   - TF-IDF + 6 algoritma: Logistic Regression, Decision Tree, Random Forest, SVM, KNN, Naive Bayes
     (80/20 split, dibandingkan sebelum dan sesudah **SMOTE**).
   - Fine-tuning `indobenchmark/indobert-large-p1`: max length 160, 15 epoch, batch 16, LR 2e-5,
     weight decay 0,01, warmup 6%, FP16, early stopping (patience 3), dilatih di Google Colab (GPU T4).
5. **Evaluation**: accuracy, macro F1, classification report, confusion matrix.
6. **Deployment**: model disimpan (`joblib` & format Hugging Face) dan ditampilkan lewat dashboard Streamlit.

### Word cloud per kelas

| Positif | Negatif | Netral |
|:---:|:---:|:---:|
| ![Positif](assets/wordcloud_positif.png) | ![Negatif](assets/wordcloud_negatif.png) | ![Netral](assets/wordcloud_netral.png) |

### Confusion matrix IndoBERT (validation)

![Confusion matrix IndoBERT](assets/confusion_matrix_indobert.png)

## Keterbatasan & Catatan Jujur

- **Label berasal dari leksikon, bukan anotasi manusia.** Model sebenarnya belajar meniru aturan InSet, sehingga
  akurasi mengukur seberapa baik model menebak label leksikon, bukan sentimen "sebenarnya". Komentar sarkastik,
  campuran bahasa, atau slang bisa salah dilabeli.
- Kedua pipeline memakai preprocessing yang berbeda sehingga distribusi label ikut berbeda
  (mis. Negatif 666 pada pipeline tradisional vs 1.164 pada pipeline IndoBERT). Perbandingan akhir
  (tabel Ringkasan Hasil) memakai split validation yang sama.
- Dataset kecil dan hanya dari satu video, sehingga hasil belum tentu berlaku untuk platform atau produk lain.
- *Eval loss* IndoBERT cukup tinggi (2,62) di akhir training, indikasi overfitting pada data kecil.

## Rencana Pengembangan

- Anotasi manual sebagian data sebagai *gold standard* untuk mengevaluasi hasil pelabelan leksikon.
- Mencoba model Indonesia yang lebih ringan (mis. IndoBERT-base) dan *class weighting* sebagai alternatif SMOTE.
- Menambah data dari video/platform lain dan melakukan cross-validation.
- Menambahkan analisis topik (aspek: kamera, harga, desain, baterai).

## Cara Menjalankan

```bash
git clone https://github.com/Kalsaarnmy/sentiment-analysis-iphone17.git
cd sentiment-analysis-iphone17
pip install -r requirements.txt
jupyter notebook notebooks/sentiment_analysis_iphone17.ipynb
```

Notebook awalnya dijalankan di Google Colab (GPU T4). Untuk crawling ulang, buat API key YouTube Data API v3
dan simpan di environment variable (**jangan** menaruh API key langsung di notebook).
Siapkan juga `data/kamusKataBaku.xlsx` (lihat [`data/README.md`](data/README.md)).

## Struktur Repo

```
sentiment-analysis-iphone17/
├── README.md
├── requirements.txt
├── notebooks/        # notebook utama (end-to-end)
├── assets/           # gambar hasil untuk README
├── data/             # panduan data (data mentah tidak di-commit)
├── app/              # kode dashboard Streamlit
└── reports/          # laporan / slide presentasi
```

## Tim

Proyek Forum Group Discussion (FGD), dikerjakan oleh:

Almirah Laksita Chandrawati, Davicho Widiyatmoko, Faizah Rizki Auliawati, Inanda Kalsa Ratnamaya,
Irsyad Nur Candra Putra, Muhammad Fitrah Pratama, Muhammad Naufal, Nazwa Akilla Zahra.

**Kontribusi saya:** 

Sebagai bagian dari tim inti yang berisikan Davicho Widiyatmoko, Inanda kalsa (saya), Nazwa Akilla saya berperan dalam pengembangan proyek secara keseluruhan, mulai dari perencanaan awal, perancangan alur pengerjaan, hingga implementasi teknis. Saya juga terlibat dalam proses pengembangan model, pengolahan data, serta koordinasi antaranggota tim untuk memastikan proyek berjalan sesuai tujuan.

**Peran:** Anggota Tim Inti (Pengembangan dan Implementasi Proyek).
Terlibat dalam perencanaan, pengembangan, implementasi teknis, serta koordinasi proyek sejak tahap awal hingga selesai.

## Teknologi

Python, pandas, scikit-learn, imbalanced-learn, NLTK, Sastrawi, PyTorch, Hugging Face Transformers,
WordCloud, matplotlib, seaborn, Streamlit, Google Colab.

## Referensi

- Wilie, B., et al. (2020). *IndoNLU: Benchmark and Resources for Evaluating Indonesian Natural Language Understanding*. AACL-IJCNLP 2020 (sumber model `indobenchmark/indobert-large-p1`).
- Koto, F., & Rahmaningtyas, G. Y. (2017). *InSet Lexicon: Evaluation of a Word List for Indonesian Sentiment Analysis in Microblogs*. IALP 2017 (https://github.com/fajri91/InSet)
- YouTube Data API v3 (https://developers.google.com/youtube/v3)
=======
# iphone17-sentiment-analysis
Comparative sentiment analysis of iPhone 17 using Traditional Machine Learning and IndoBERT to analyze public opinions and sentiment.
>>>>>>> c9d3c1c8c6593cedce74d319ae42a82a248e9b4b
