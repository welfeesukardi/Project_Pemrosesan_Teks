# Analisis Opini Publik Program Makan Bergizi Gratis (MBG)

Repositori proyek mata kuliah Pemrosesan Teks untuk menganalisis opini publik terhadap program Makan Bergizi Gratis (MBG) di platform X pada periode Januari 2025 hingga Oktober 2026. Analisis mencakup pemetaan topik (pelaksanaan program, kualitas makanan, dan keamanan pangan) dengan LDA dan BERTopic, serta klasifikasi sentimen dengan IndoBERT pada 9.226 tweet berbahasa Indonesia.

## Struktur repositori

| Path | Isi |
|---|---|
| [`notebook/01_pipeline_analisis_opini_mbg.ipynb`](notebook/01_pipeline_analisis_opini_mbg.ipynb) | Notebook utama yang mencakup integrasi data, pra-pemrosesan, pemodelan topik, analisis sentimen, tren waktu, dan analisis kesalahan. |
| [`notebook/02_pelabelan_manual_gold_set.ipynb`](notebook/02_pelabelan_manual_gold_set.ipynb) | Notebook untuk sampling berstrata (400 tweet), pembuatan template Excel pelabelan, uji reliabilitas Cohen's Kappa, dan kompilasi 333 gold label. |
| [`notebook/scrap.ipynb`](notebook/scrap.ipynb) | Skrip pengambilan tweet X memakai Playwright (token autentikasi diganti placeholder). |
| [`data/`](data) | Dataset mentah dari tiga sumber: `code_scraper/`, `web_scraper/` (19 berkas), dan `mendeley_data/`. |
| [`pelabelan/`](pelabelan) | Berkas pelabelan manual (`label_A.xlsx`, `label_B.xlsx`, `perlu_diskusi.xlsx`, `sampel_kunci.csv`) serta hasil rekonsiliasi [`pelabelan/gold_label.csv`](pelabelan/gold_label.csv). |
| [`output/`](output) | Keluaran analisis (23 CSV dan 14 PNG) dan berkas cache (`cache_stemming.json`, `cache_lda/`, `bertopic_embeddings.npy`, `kamus_slang.csv`, prediksi OOF dan penuh IndoBERT). |
| [`requirements.txt`](requirements.txt) | Daftar pustaka Python yang dipakai ketiga notebook. |

## Alur pengerjaan

Setiap notebook mendeteksi folder root proyek (`ROOT_DIR`) secara otomatis, sehingga bisa dijalankan dari dalam folder `notebook/` maupun dari root repositori.

1. Integrasi data, deduplikasi, dan EDA awal. Tiga sumber data (11.588 baris mentah) digabung dengan skema dan zona waktu WIB yang diseragamkan. Teks kosong, baris yang hanya berisi simbol/URL/mention, dan duplikat dihapus menjadi 9.296 tweet unik, lalu disaring berdasarkan bahasa Indonesia dan kata kunci MBG hingga tersisa 9.226 tweet bersih di `output/mbg_clean.csv`.
2. Pra-pemrosesan teks dua jalur. Jalur transformer (`teks_bert` dengan konversi emoji ke kata Indonesia, `teks_bertopic` tanpa emoji) menerapkan normalisasi huruf berulang dan kamus bahasa gaul berisi 4.345 entri. Jalur LDA menguji 4 skenario (`lda_dasar`, `lda_stop`, `lda_stem`, `lda_stop_stem`) dengan `Sastrawi` dan daftar pengecualian stemming (`STEM_KECUALI`).
3. Pelabelan manual gold set (notebook pendamping). Dari data bersih diambil sampel berstrata 400 tweet (50 tweet per kuartal) untuk dilabeli secara terpisah oleh 2 pelabel. Uji Cohen's Kappa menghasilkan 0.387 untuk relevansi, 0.444 untuk sentimen, dan 0.386 untuk aspek. Rekonsiliasi keduanya menghasilkan 333 tweet relevan di [`pelabelan/gold_label.csv`](pelabelan/gold_label.csv).
4. Pemodelan topik dan ekstraksi fitur. Baseline LDA (grid search 4 skenario x 6 nilai `K`) dibandingkan dengan BERTopic (embedding `paraphrase-multilingual-MiniLM-L12-v2` + UMAP 5D + KMeans 15 klaster + c-TF-IDF). Perubahan topik dilacak sepanjang waktu (`topics_over_time`), dipetakan ke 3 aspek penelitian ditambah `lainnya`, lalu diekstrak kata khas TF-IDF (unigram-bigram) per aspek.
5. Analisis sentimen dan evaluasi model. Model `indobenchmark/indobert-base-p1` dilatih ulang memakai Stratified 5-Fold Cross-Validation dengan class weights pada 333 gold label, dibandingkan terhadap baseline TF-IDF + Linear SVM dan TF-IDF + Logistic Regression pada lipatan CV yang sama, kemudian dipakai memprediksi sentimen seluruh 9.226 tweet.
6. Dinamika waktu dan analisis kesalahan. Pergeseran proporsi sentimen dianalisis per kuartal, bulan, dan aspek terhadap peristiwa terkait, dilengkapi ekstraksi kata khas TF-IDF per kuartal dan pengelompokan 66 kesalahan prediksi out-of-fold beserta contoh tweet aslinya.

## Ringkasan hasil

### Pemodelan topik ([`output/perbandingan_lda_bertopic.csv`](output/perbandingan_lda_bertopic.csv))

| Model | Jumlah topik | Jumlah dokumen | Topic coherence (`C_v`) |
|---|---:|---:|---:|
| LDA (`lda_stop_stem`) | 4 | 8.000 | 0.4506 |
| BERTopic (MiniLM + UMAP + KMeans + c-TF-IDF) | 15 | 9.077 | 0.6220 |

### Evaluasi klasifikasi sentimen 5-Fold CV ([`output/sentimen_evaluasi_cv.csv`](output/sentimen_evaluasi_cv.csv))

| Model | Skema validasi | Accuracy | Macro Precision | Macro Recall | Macro F1 | Weighted F1 |
|---|---|---:|---:|---:|---:|---:|
| IndoBERT (`indobenchmark/indobert-base-p1`) | Stratified 5-Fold CV (n=333) | 0.8018 | 0.7708 | 0.7434 | 0.7553 | 0.8000 |
| Baseline: TF-IDF + Linear SVM | Stratified 5-Fold CV (n=333) | 0.7538 | 0.7560 | 0.6786 | 0.7077 | 0.7482 |
| Baseline: TF-IDF + Logistic Regression | Stratified 5-Fold CV (n=333) | 0.7508 | 0.7257 | 0.6802 | 0.6984 | 0.7475 |

### Distribusi sentimen pada 9.226 tweet

- Keseluruhan: negatif 59.1%, netral 24.2%, positif 16.6%.
- Per aspek (BERTopic): `pelaksanaan_program` 4.781 tweet (56.0% negatif), `kualitas_makanan` 1.269 tweet (66.5% negatif), `keamanan_pangan` 775 tweet (61.5% negatif), dan `lainnya` 2.401 tweet (60.7% negatif).
- Kesalahan prediksi OOF: 66 dari 333 tweet salah diprediksi (19.8%), terutama pada kalimat ambigu atau opini campuran (29 kasus), berita faktual bernada isu negatif (20 kasus), dan teks terpotong dari `web_scraper` (9 kasus).

![Proporsi sentimen publik per aspek program MBG](output/sentimen_per_aspek.png)

![Dinamika proporsi sentimen per kuartal dan bulan](output/tren_sentimen_waktu.png)

## Cara menjalankan

Proyek ini memakai Python 3 dengan pustaka utama `pandas`, `numpy`, `scikit-learn`, `Sastrawi`, `emoji`, `gensim`, `bertopic`, `sentence-transformers`, `umap-learn`, `torch`, `transformers`, `matplotlib`, `seaborn`, `wordcloud`, `openpyxl`, dan `playwright`.

### Instalasi

```bash
pip install -r requirements.txt
```

### Menjalankan pipeline dengan cache

Secara default, `USE_CACHE = True` di sel konfigurasi [`notebook/01_pipeline_analisis_opini_mbg.ipynb`](notebook/01_pipeline_analisis_opini_mbg.ipynb) memakai cache stemming, model LDA terbaik, embedding BERTopic, dan prediksi IndoBERT di folder `output/` sehingga eksekusi selesai dalam kurang dari 1 menit di CPU.

```bash
cd notebook
python -m nbconvert --to notebook --execute --inplace 01_pipeline_analisis_opini_mbg.ipynb
```

Notebook juga dapat dibuka di Jupyter atau VS Code lalu dijalankan lewat menu Run All.

### Melatih ulang model dari awal

Ubah `USE_CACHE = False` pada sel konfigurasi (Cell 2) di [`notebook/01_pipeline_analisis_opini_mbg.ipynb`](notebook/01_pipeline_analisis_opini_mbg.ipynb), lalu jalankan seluruh sel (disarankan memakai GPU atau Colab). Bobot model fine-tuned IndoBERT akan disimpan ke `output/model_indobert_mbg/` yang sudah dikecualikan oleh `.gitignore`.

### Pengambilan data ulang dari X (opsional)

Jika ingin menjalankan [`notebook/scrap.ipynb`](notebook/scrap.ipynb), pasang browser Playwright terlebih dahulu lalu isi `AUTH_TOKEN` dan `CT0_TOKEN` akun X sendiri (jangan pernah commit token asli ke repositori):

```bash
playwright install chromium
```
