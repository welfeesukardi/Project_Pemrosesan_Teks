<div align="center">
  <h1>Project_Pemrosesan_Teks</h1>
  <p><strong>Analisis Opini Publik tentang Program Makan Bergizi Gratis (MBG) pada Platform X</strong></p>

  <p align="center">
    <img src="https://img.shields.io/badge/Task-Topic_Modeling_%26_Sentiment_Analysis-blue?style=flat-square" alt="Task">
    <img src="https://img.shields.io/badge/Language-Python_3-3776AB?style=flat-square&logo=python&logoColor=white" alt="Language">
    <img src="https://img.shields.io/badge/Dataset-9%2C226_Tweets-2ca02c?style=flat-square" alt="Dataset">
    <img src="https://img.shields.io/badge/IndoBERT_Macro_F1-0.7553-orange?style=flat-square" alt="Macro F1">
  </p>

  <p align="center">
    Pipeline pemrosesan teks end-to-end untuk memetakan topik utama (kualitas makanan, keamanan pangan, dan pelaksanaan program) serta dinamika sentimen publik terhadap program MBG pada Januari 2025 hingga Oktober 2026.
  </p>
</div>

## Tech Stack

![Python](https://img.shields.io/badge/python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54)
![NumPy](https://img.shields.io/badge/numpy-%23013243.svg?style=for-the-badge&logo=numpy&logoColor=white)
![Pandas](https://img.shields.io/badge/pandas-%23150458.svg?style=for-the-badge&logo=pandas&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-%23F7931E.svg?style=for-the-badge&logo=scikit-learn&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-%23EE4C2C.svg?style=for-the-badge&logo=PyTorch&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-%23ffffff.svg?style=for-the-badge&logo=Matplotlib&logoColor=black)
![Git](https://img.shields.io/badge/git-%23F05033.svg?style=for-the-badge&logo=git&logoColor=white)

Pustaka NLP dan pendukung yang digunakan dalam pipeline: `Sastrawi`, `emoji`, `gensim` (LDA & Coherence), `bertopic`, `sentence-transformers` (`paraphrase-multilingual-MiniLM-L12-v2`), `umap-learn`, `transformers` (`indobenchmark/indobert-base-p1`), `seaborn`, `openpyxl`, dan `playwright`.

## Struktur Repositori

| Path | Peran |
|---|---|
| [`notebook/01_pipeline_analisis_opini_mbg.ipynb`](notebook/01_pipeline_analisis_opini_mbg.ipynb) | Pipeline utama end-to-end (Tahap 1 hingga 6: integrasi data, pra-pemrosesan, pemodelan topik, analisis sentimen, tren waktu, dan analisis kesalahan). |
| [`notebook/02_pelabelan_manual_gold_set.ipynb`](notebook/02_pelabelan_manual_gold_set.ipynb) | Notebook pendamping human-in-the-loop untuk sampling berstrata (400 tweet), pembuatan template Excel, uji reliabilitas Cohen's Kappa, dan kompilasi 333 gold label. |
| [`notebook/scrap.ipynb`](notebook/scrap.ipynb) | Skrip pengumpulan tweet X berbasis Playwright (token autentikasi disensor sebagai placeholder). |
| [`data/`](data) | Dataset mentah dari 3 sumber: `code_scraper/`, `web_scraper/` (19 berkas), dan `mendeley_data/`. |
| [`pelabelan/`](pelabelan) | Berkas pelabelan manual (`label_A.xlsx`, `label_B.xlsx`, `perlu_diskusi.xlsx`, `sampel_kunci.csv`) dan hasil rekonsiliasi [`pelabelan/gold_label.csv`](pelabelan/gold_label.csv). |
| [`output/`](output) | Seluruh keluaran analisis (23 CSV dan 11 PNG) serta cache reprodusibilitas (`cache_stemming.json`, `cache_lda/`, `bertopic_embeddings.npy`, `kamus_slang.csv`, prediksi OOF & penuh IndoBERT). |
| [`requirements.txt`](requirements.txt) | Daftar pustaka Python yang dipakai ketiga notebook. |

## Alur Pipeline

Seluruh notebook secara otomatis mendeteksi folder root proyek (`ROOT_DIR`), sehingga dapat dijalankan langsung dari dalam folder `notebook/` maupun dari root proyek.

1. **Integrasi Data, Deduplikasi, dan EDA Awal** - Menggabungkan 3 sumber data (11.588 baris mentah), menyamakan skema dan zona waktu WIB, menghapus teks kosong/simbol/duplikat (9.296 unik), lalu menyaring bahasa Indonesia dan relevansi kata kunci MBG hingga tersisa 9.226 tweet bersih (`output/mbg_clean.csv`).
2. **Pra-pemrosesan Teks Dua Jalur** - Jalur Transformer (`teks_bert` dengan konversi emoji ke kata Indonesia, `teks_bertopic` tanpa emoji) menggunakan normalisasi huruf berulang dan kamus bahasa gaul (4.345 entri). Jalur LDA menguji 4 skenario (`lda_dasar`, `lda_stop`, `lda_stem`, `lda_stop_stem`) dengan `Sastrawi` dan daftar pengecualian stemming (`STEM_KECUALI`).
3. **Pelabelan Manual Gold Set (Notebook Pendamping)** - Mengambil sampel berstrata 400 tweet (50 tweet per kuartal) untuk dilabeli 2 pelabel independen, diuji dengan Cohen's Kappa (relevansi 0.387, sentimen 0.444, aspek 0.386), lalu direkonsiliasi menjadi 333 tweet relevan di [`pelabelan/gold_label.csv`](pelabelan/gold_label.csv).
4. **Feature Engineering dan Pemodelan Topik** - Membandingkan baseline LDA (grid search 4 skenario x 6 nilai `K`) terhadap BERTopic (embedding MiniLM + UMAP 5D + KMeans 15 klaster + c-TF-IDF), melacak dinamika topik (`topics_over_time`), memetakan topik ke 3 aspek penelitian + `lainnya`, serta mengekstrak kata khas TF-IDF (unigram-bigram) per aspek.
5. **Analisis Sentimen dan Evaluasi Model** - Melatih ulang `indobenchmark/indobert-base-p1` dengan Stratified 5-Fold Cross-Validation dan class weights pada 333 gold label, membandingkannya terhadap baseline TF-IDF + Linear SVM dan TF-IDF + Logistic Regression pada lipatan CV yang sama, lalu mengklasifikasikan seluruh 9.226 tweet.
6. **Dinamika Waktu dan Analisis Kesalahan** - Menganalisis pergeseran proporsi sentimen per kuartal, bulan, dan aspek terhadap peristiwa penting, mengekstrak kata khas TF-IDF per kuartal, dan mengelompokkan 66 kesalahan prediksi out-of-fold beserta contoh tweet aslinya.

## Ringkasan Hasil Utama

### Pemodelan Topik ([`output/perbandingan_lda_bertopic.csv`](output/perbandingan_lda_bertopic.csv))

| Model | Jumlah Topik | Jumlah Dokumen | Topic Coherence (`C_v`) |
|---|---:|---:|---:|
| LDA (`lda_stop_stem`) | 4 | 8.000 | 0.4506 |
| **BERTopic (MiniLM + UMAP + KMeans + c-TF-IDF)** | **15** | **9.077** | **0.6220** |

### Evaluasi Klasifikasi Sentimen 5-Fold CV ([`output/sentimen_evaluasi_cv.csv`](output/sentimen_evaluasi_cv.csv))

| Model | Skema Validasi | Accuracy | Macro Precision | Macro Recall | Macro F1 | Weighted F1 |
|---|---|---:|---:|---:|---:|---:|
| **IndoBERT (`indobenchmark/indobert-base-p1`)** | Stratified 5-Fold CV (n=333) | **0.8018** | **0.7708** | **0.7434** | **0.7553** | **0.8000** |
| Baseline: TF-IDF + Linear SVM | Stratified 5-Fold CV (n=333) | 0.7538 | 0.7560 | 0.6786 | 0.7077 | 0.7482 |
| Baseline: TF-IDF + Logistic Regression | Stratified 5-Fold CV (n=333) | 0.7508 | 0.7257 | 0.6802 | 0.6984 | 0.7475 |

### Distribusi Sentimen pada 9.226 Tweet

- **Keseluruhan:** Negatif 59.1%, Netral 24.2%, Positif 16.6%.
- **Per Aspek (BERTopic):** `pelaksanaan_program` (4.781 tweet; 56.0% negatif), `kualitas_makanan` (1.269 tweet; 66.5% negatif), `keamanan_pangan` (775 tweet; 61.5% negatif), dan `lainnya` (2.401 tweet; 60.7% negatif).
- **Analisis Kesalahan OOF:** 66 dari 333 tweet salah diprediksi (19.8%), didominasi kalimat ambigu/opini campuran (29 kasus), berita faktual bernada isu negatif (20 kasus), dan teks terpotong dari `web_scraper` (9 kasus).

<p align="center">
  <img src="output/sentimen_per_aspek.png" alt="Proporsi Sentimen Publik per Aspek Program MBG" width="78%">
</p>

<p align="center">
  <img src="output/tren_sentimen_waktu.png" alt="Dinamika Proporsi Sentimen per Kuartal dan Bulan" width="90%">
</p>

## Cara Menjalankan

### 1. Instalasi Dependensi

```bash
pip install -r requirements.txt
```

### 2. Menjalankan Pipeline Utama (Mode Cepat & Reprodusibel)

Secara default, `USE_CACHE = True` di sel konfigurasi [`notebook/01_pipeline_analisis_opini_mbg.ipynb`](notebook/01_pipeline_analisis_opini_mbg.ipynb) memanfaatkan cache stemming, model LDA terbaik, embedding BERTopic, dan prediksi IndoBERT di folder `output/` sehingga seluruh pipeline selesai dalam kurang dari 1 menit di CPU.

```bash
cd notebook
python -m nbconvert --to notebook --execute --inplace 01_pipeline_analisis_opini_mbg.ipynb
```

Atau buka [`notebook/01_pipeline_analisis_opini_mbg.ipynb`](notebook/01_pipeline_analisis_opini_mbg.ipynb) di Jupyter / VS Code lalu pilih **Run All**.

### 3. Melatih Ulang Seluruh Model dari Nol (Disarankan di GPU / Colab)

Ubah `USE_CACHE = False` pada sel konfigurasi (Cell 2) di [`notebook/01_pipeline_analisis_opini_mbg.ipynb`](notebook/01_pipeline_analisis_opini_mbg.ipynb), lalu jalankan seluruh sel. Model fine-tuned IndoBERT akan tersimpan ke `output/model_indobert_mbg/` (dikecualikan oleh `.gitignore`).

### 4. Menjalankan Ulang Scraping X (Opsional)

Untuk memakai [`notebook/scrap.ipynb`](notebook/scrap.ipynb), pasang browser Playwright lalu isi `AUTH_TOKEN` dan `CT0_TOKEN` milik akun X sendiri (jangan pernah melakukan commit token asli ke repositori):

```bash
playwright install chromium
```
