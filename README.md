# Analisis Sentimen Review Aplikasi Fizzo Novel Menggunakan Machine Learning

## Deskripsi Proyek

Proyek ini bertujuan untuk melakukan analisis sentimen terhadap ulasan pengguna aplikasi **Fizzo Novel** yang diperoleh dari Google Play Store. Analisis dilakukan menggunakan teknik **Natural Language Processing (NLP)** dan algoritma **Machine Learning** untuk mengklasifikasikan sentimen pengguna ke dalam kategori **positif** dan **negatif**.

Dataset diperoleh melalui proses scraping review aplikasi Fizzo Novel menggunakan library `google-play-scraper`.

---

## Dataset

### Sumber Data

Google Play Store – Fizzo Novel

### Jumlah Data

* Total review yang dikumpulkan: ±10.000 review

### Atribut Dataset

| Kolom         | Keterangan              |
| ------------- | ----------------------- |
| content       | Isi ulasan pengguna     |
| score         | Rating pengguna (1–5)   |
| at            | Tanggal ulasan          |
| thumbsUpCount | Jumlah like pada ulasan |
| appVersion    | Versi aplikasi          |

Dataset hasil scraping disimpan pada file:

```text
raw_playstore_fizzo.csv
```

---

## Struktur Proyek

```text
submission_fizzo4/
│
├── scraping_fizzo.ipynb
├── pelatihan_model_fizzo.ipynb
├── raw_playstore_fizzo.csv
├── requirements.txt
└── README.md
```

Keterangan:

* `scraping_fizzo.ipynb` : proses pengambilan data review dari Google Play Store.
* `pelatihan_model_fizzo.ipynb` : preprocessing, labeling, training, dan evaluasi model.
* `raw_playstore_fizzo.csv` : dataset hasil scraping.
* `requirements.txt` : daftar dependensi proyek.
* `README.md` : dokumentasi proyek.

---

## Tahapan Proyek

### 1. Data Collection

Pengumpulan data dilakukan menggunakan library:

```python
google-play-scraper
```

Review aplikasi diambil langsung dari Google Play Store dan disimpan dalam format CSV.

---

### 2. Data Cleaning

Tahapan pembersihan data meliputi:

* Menghapus data kosong (missing value)
* Menghapus data duplikat
* Menghapus URL
* Menghapus emoji
* Menghapus tanda baca
* Menghapus angka
* Mengubah huruf menjadi lowercase

Contoh:

```text
Aplikasinya BAGUS BANGET!!!
```

menjadi

```text
aplikasinya bagus banget
```

---

### 3. Text Preprocessing

Proses preprocessing yang dilakukan:

#### Case Folding

Mengubah seluruh teks menjadi huruf kecil.

#### Tokenizing

Memecah kalimat menjadi token kata.

#### Normalisasi Kata

Mengubah kata tidak baku menjadi kata baku.

Contoh:

```text
bgt → banget
gk → tidak
ga → tidak
```

#### Stopword Removal

Menghapus kata yang tidak memiliki makna sentimen.

Contoh:

```text
yang
dan
atau
itu
```

#### Stemming

Mengubah kata berimbuhan menjadi kata dasar menggunakan library Sastrawi.

Contoh:

```text
membacakan
dibacakan
pembacaan
```

menjadi

```text
baca
```

---

### 4. Pelabelan Sentimen

Pelabelan dilakukan menggunakan pendekatan **Lexicon Based Sentiment Analysis**.

Skema pelabelan:

```text
Skor > 0  → Positif
Skor < 0  → Negatif
Skor = 0  → Netral
```

Pada tahap pelatihan model, data dengan label netral tidak digunakan sehingga klasifikasi dilakukan menjadi dua kelas:

* Positif
* Negatif

---

### 5. Feature Extraction

Representasi teks dilakukan menggunakan:

```python
TF-IDF Vectorizer
```

TF-IDF digunakan untuk mengubah data teks menjadi representasi numerik yang dapat diproses oleh algoritma machine learning.

---

### 6. Model Training

Tahapan pelatihan model meliputi:

1. Pembagian data train dan test
2. Transformasi TF-IDF
3. Pelatihan model klasifikasi
4. Evaluasi performa model

Metode evaluasi yang digunakan:

* Accuracy
* Precision
* Recall
* F1-Score
* Confusion Matrix

---

## Alur Sistem

```text
Scraping Review
       │
       ▼
Raw Dataset
       │
       ▼
Data Cleaning
       │
       ▼
Preprocessing Text
       │
       ▼
Sentiment Labeling
       │
       ▼
TF-IDF Vectorization
       │
       ▼
Machine Learning Model
       │
       ▼
Sentiment Prediction
```

---

## Instalasi

Clone repository:

```bash
git clone https://github.com/username/fizzo-sentiment-analysis.git
```

Masuk ke folder proyek:

```bash
cd fizzo-sentiment-analysis
```

Install dependensi:

```bash
pip install -r requirements.txt
```

---

## Menjalankan Notebook

Jalankan Jupyter Notebook:

```bash
jupyter notebook
```

Buka file:

```text
scraping_fizzo.ipynb
```

atau

```text
pelatihan_model_fizzo.ipynb
```

---

## Hasil

Model machine learning berhasil digunakan untuk mengklasifikasikan sentimen review pengguna aplikasi Fizzo Novel menjadi sentimen positif dan negatif berdasarkan isi ulasan yang diberikan pengguna.

---

## Teknologi yang Digunakan

* Python
* Pandas
* NumPy
* Scikit-Learn
* Sastrawi
* NLTK
* Matplotlib
* Seaborn
* Google Play Scraper
* Jupyter Notebook

---

## Author

Ahmad Asyhadi

Submission Analisis Sentimen – Machine Learning
