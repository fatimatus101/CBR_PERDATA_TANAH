# Sistem Case-Based Reasoning (CBR) — Putusan Perdata Tanah

> **Mata Kuliah:** Penalaran Komputer   
> **Program Studi:** Informatika, Fakultas Teknik, Universitas Muhammadiyah Malang  
> **Domain Perkara:** Perdata Tanah (Sengketa Tanah) — Kasasi & Peninjauan Kembali  
> **Sumber Data:** Direktori Putusan Mahkamah Agung Republik Indonesia

---

## Daftar Isi

1. [Deskripsi Proyek](#deskripsi-proyek)
2. [Anggota Tim](#anggota)
3. [Struktur Folder](#struktur-folder)
4. [Persyaratan Sistem](#persyaratan-sistem)
5. [Cara Instalasi](#cara-instalasi)
6. [Cara Menjalankan Pipeline](#cara-menjalankan-pipeline)
7. [Penjelasan Tiap Notebook](#penjelasan-tiap-notebook)
8. [Output yang Dihasilkan](#output-yang-dihasilkan)
9. [Contoh Penggunaan Fungsi Utama](#contoh-penggunaan-fungsi-utama)
10. [Catatan Teknis](#catatan-teknis)

---

## Deskripsi Proyek

Proyek ini mengimplementasikan sistem **Case-Based Reasoning (CBR)** berbasis Python untuk mendukung analisis putusan pengadilan perkara **Perdata Tanah**. Sistem ini mengikuti siklus CBR penuh:

```
[Retrieve] → [Reuse] → [Revise] → [Retain]
```

| Tahap | Notebook | Fungsi |
|-------|----------|--------|
| **Case Base** | `1_preprocessing.ipynb` | Konversi PDF → teks bersih |
| **Representation** | `2_representation.ipynb` | Ekstraksi metadata & fitur hukum |
| **Retrieve** | `3_retrieval.ipynb` | TF-IDF + SVM, fungsi `retrieve()` |
| **Reuse** | `4_solution_reuse.ipynb` | Prediksi amar putusan baru |
| **Evaluate** | `5_evaluation.ipynb` | Accuracy, Precision, Recall, F1 |

**Dataset:** 32 dokumen putusan PDF dari [putusan.mahkamahagung.go.id](https://putusan3.mahkamahagung.go.id)

---

## Anggota Tim

| Nama | NIM |
|------|-----|
| *Fatimatus Zahroh* | *202310370311271* |

---

## Struktur Folder

```
CBR_PERDATA_TANAH/
│
├── data/
│   ├── pdf/                             ← 32 file PDF putusan 
│   ├── raw/                             ← Teks bersih hasil ekstraksi PDF
│   │   ├── case_001.txt
│   │   ├── case_002.txt
│   │   └── ... (total 32 file)
│   ├── processed/
│   │   ├── cases.csv                    ← Dataset terstruktur (input model)
│   │   └── cases.json                   ← Dataset lengkap format JSON
│   ├── eval/
│   │   ├── queries.json                 ← Query uji + ground truth case_id
│   │   ├── retrieval_metrics.csv        ← Metrik retrieval per metode
│   │   ├── retrieval_details.csv        ← Detail hasil per query
│   │   ├── prediction_metrics.csv       ← Metrik prediksi amar putusan
│   │   ├── prediction_details.csv       ← Detail prediksi per query
│   │   ├── retrieval_charts.png  ← Grafik bar chart 
│   │   └── error_analysis.txt           ← Analisis kegagalan sistem
│   └── results/
│       └── predictions.csv              ← Hasil prediksi 5 kasus demo
│
├── logs/
│   ├── cleaning.log                     ← Log proses pembersihan teks
│   ├── cleaning.csv                     ← Tabel status validasi per dokumen
│   └── domain_validation.csv            ← Log validasi relevansi domain tanah
│
├── models/
│   ├── tfidf_vectorizer.pkl             ← Model TF-IDF tersimpan
│   ├── svm_model.pkl                    ← Model SVM tersimpan
│   └── svm_vectorizer.pkl               ← Vectorizer khusus SVM
│
├── notebooks/
│   ├── 1_preprocessing.ipynb            ← Tahap 1: Case Base
│   ├── 2_representation.ipynb           ← Tahap 2: Case Representation
│   ├── 3_retrieval.ipynb                ← Tahap 3: Case Retrieval
│   ├── 4_solution_reuse.ipynb           ← Tahap 4: Solution Reuse
│   └── 5_evaluation.ipynb               ← Tahap 5: Model Evaluation
│
├── .gitignore
├── requirements.txt
└── README.md
```

---

## Persyaratan Sistem

| Kebutuhan | Versi Minimum |
|-----------|---------------|
| Python | 3.9 atau lebih baru |
| pip | 21.0 atau lebih baru |
| Sistem Operasi | Windows 10 / macOS / Ubuntu 20.04 |
| Editor | VS Code + ekstensi Jupyter |

---

## Cara Instalasi

### Langkah 1 — Clone Repository

```bash
git clone https://github.com/<username>/<nama-repo>.git
cd CBR_PERDATA_TANAH
```

> Atau unduh dan ekstrak ZIP dari GitHub, lalu buka foldernya di VS Code (`File → Open Folder`).

---

### Langkah 2 — Buat Virtual Environment (Opsional)

**Windows:**
```bash
python -m venv venv
venv\Scripts\activate
```

**macOS / Linux:**
```bash
python3 -m venv venv
source venv/bin/activate
```

---

### Langkah 3 — Install Semua Library

```bash
pip install -r requirements.txt
```

Isi `requirements.txt`:
```
pypdf>=3.0.0
pandas>=1.5.0
numpy>=1.23.0
scikit-learn>=1.2.0
joblib>=1.2.0
tqdm>=4.64.0
matplotlib>=3.6.0
```

> **Alternatif:** Setiap notebook juga memiliki cell pertama berisi `%pip install ...` yang bisa dijalankan langsung dari dalam VS Code tanpa perlu terminal.

---

### Langkah 4 — Siapkan Data PDF

Salin **32 file PDF putusan** ke dalam folder `data/pdf/`:

```
CBR_PERDATA_TANAH/
└── data/
    └── pdf/
        ├── putusan_44_k_pdt_2026_...pdf
        ├── putusan_168_pk_pdt_2026_...pdf
        └── ... (total 32 file)
```

> Unduh dari [putusan3.mahkamahagung.go.id](https://putusan3.mahkamahagung.go.id)  
> dengan filter: **Klasifikasi → Perdata → Tanah**

---

## Cara Menjalankan Pipeline

### Cara 1 — Via VS Code 
1. Buka folder `CBR_PERDATA_TANAH` di VS Code
2. Pastikan ekstensi **Jupyter** (dari Microsoft) sudah terinstall
3. Buka notebook di folder `notebooks/` **sesuai urutan berikut**
4. Jalankan setiap cell dengan menekan `Shift + Enter`

**Urutan wajib — tidak boleh dibalik:**

```
1_preprocessing.ipynb
        ↓
2_representation.ipynb
        ↓
3_retrieval.ipynb
        ↓
4_solution_reuse.ipynb
        ↓
5_evaluation.ipynb
```

>  **Penting:** Setiap notebook membaca output dari notebook sebelumnya.  
> Jika ada notebook yang dilewati, notebook berikutnya akan error karena file input tidak ada.

---

### Cara 2 — Via Terminal (Jupyter Notebook)

Install Jupyter terlebih dahulu:

```bash
pip install jupyter
```

Jalankan server Jupyter:

```bash
jupyter notebook
```

Browser akan terbuka otomatis. Navigasi ke folder `notebooks/` dan jalankan setiap notebook secara berurutan dengan menekan tombol **▶ Run All Cells**.

---

### Cara 3 — Via Terminal (Otomatis End-to-End)

Untuk menjalankan seluruh pipeline sekaligus dari terminal tanpa membuka browser:

```bash
# Install nbconvert jika belum ada
pip install nbconvert

# Masuk ke folder notebooks
cd notebooks

# Jalankan pipeline end-to-end (urutan wajib)
jupyter nbconvert --to notebook --execute 1_preprocessing.ipynb   --output 1_preprocessing.ipynb
jupyter nbconvert --to notebook --execute 2_representation.ipynb  --output 2_representation.ipynb
jupyter nbconvert --to notebook --execute 3_retrieval.ipynb       --output 3_retrieval.ipynb
jupyter nbconvert --to notebook --execute 4_solution_reuse.ipynb  --output 4_solution_reuse.ipynb
jupyter nbconvert --to notebook --execute 5_evaluation.ipynb      --output 5_evaluation.ipynb
```

> Setiap perintah akan menyimpan hasil eksekusi (beserta output cell) ke file notebook yang sama.

---

## Penjelasan Tiap Notebook

### `1_preprocessing.ipynb` — Case Base

**Tujuan:** Konversi PDF putusan → teks bersih dan tervalidasi

| Cell | Nama | Fungsi |
|------|------|--------|
| 1 | Install Library | `%pip install pypdf pandas tqdm` |
| 2 | Import & Modul | Import semua library yang dibutuhkan |
| 3 | Konfigurasi Path | Deteksi root project, buat folder otomatis |
| 4 | Verifikasi PDF | Cek jumlah file ≥ 30 dokumen di `data/pdf/` |
| 5 | Profiling Watermark | Deteksi noise khas PDF MA RI per file sampel |
| 6 | Konversi PDF→TXT | Baca tiap halaman PDF, simpan ke `data/raw/` |
| 7 | Cleaning Teks | Hapus header, footer, watermark, normalisasi |
| 8 | Validasi & Log | Hitung coverage ≥ 80%, simpan log |
| 9 | Ringkasan Korpus | Tabel status validasi semua dokumen |
| 10 | Sanity Check | Preview 2520 karakter pertama file bersih |

**Output:** `data/raw/case_*.txt` · `logs/cleaning.csv` · `logs/cleaning.log`

---

### `2_representation.ipynb` — Case Representation

**Tujuan:** Ekstraksi metadata hukum dan penyimpanan dalam format terstruktur

| Cell | Nama | Fungsi |
|------|------|--------|
| 1 | Import & Path | Setup library dan path proyek |
| 2 | Cleaning Sekunder | Hapus disclaimer dan kontak MA yang tersisa |
| 3 | Ekstraksi Metadata | Nomor perkara, tanggal, pasal, penggugat, tergugat |
| 4 | Ekstraksi Konten | Ringkasan fakta, amar putusan, label solusi |
| 5 | Feature Engineering | Keyword hits/density, validasi relevansi domain |
| 6 | Fungsi `represent_case()` | Fungsi utama yang mengintegrasikan semua ekstraksi |
| 7 | Loop Semua Kasus | Proses 32 file sekaligus menjadi DataFrame |
| 8 | Ekspor Final | Simpan `cases.csv`, `cases.json`, log domain |

**Output:** `data/processed/cases.csv` · `data/processed/cases.json` · `logs/domain_validation.csv`

---

### `3_retrieval.ipynb` — Case Retrieval

**Tujuan:** Bangun sistem pencarian kasus dengan TF-IDF dan SVM

| Cell | Nama | Fungsi |
|------|------|--------|
| 1 | Import & Load Data | Baca `cases.csv`, setup path model |
| 2 | Train/Test Split | Bagi data 80:20, stratifikasi label |
| 3 | Vektorisasi TF-IDF | Matriks fitur 8000 ngram(1,2) |
| 4 | Training LinearSVM | Latih model klasifikasi label amar putusan |
| 5 | Fungsi `retrieve()` | Cosine similarity + SVM-assisted retrieval |
| 6 | Demo Retrieval | Uji manual dengan query kasus sengketa tanah |
| 7 | Buat `queries.json` | 5–10 query parafrase + ground truth case_id |
| 8 | Data Leakage Check | Verifikasi query tidak terlalu mirip sumber |

**Output:** `models/tfidf_vectorizer.pkl` · `models/svm_model.pkl` · `data/eval/queries.json`

---

### `4_solution_reuse.ipynb` — Case Solution Reuse

**Tujuan:** Prediksi amar putusan kasus baru dari top-5 kasus paling mirip

| Cell | Nama | Fungsi |
|------|------|--------|
| 1 | Import & Load | Baca `cases.csv` dan `queries.json` |
| 2 | Rebuild TF-IDF | Bangun ulang vektor case base |
| 3 | Fungsi Retrieval | `retrieve()` dan `retrieve_with_scores()` |
| 4 | Kamus Solusi | `{case_id: amar_putusan}` untuk 32 kasus |
| 5 | Algoritma Voting | Majority vote + weighted similarity |
| 6 | Fungsi `predict_outcome()` | Mengembalikan teks amar putusan prediksi |
| 7 | Sanity Check | Verifikasi tipe output = string |
| 8 | Prediksi Massal | Proses semua query, simpan `predictions.csv` |

**Output:** `data/results/predictions.csv`

---

### `5_evaluation.ipynb` — Model Evaluation

**Tujuan:** Ukur performa CBR secara kuantitatif dan analisis kegagalan

| Cell | Nama | Fungsi |
|------|------|--------|
| 1 | Import & Load | Baca data dari semua tahap sebelumnya |
| 2 | Rebuild Model | Bangun ulang TF-IDF + SVM konsisten Tahap 3 |
| 3 | Fungsi Retrieval | Identik dengan Tahap 3 & 4 |
| 4 | Fungsi `eval_retrieval()` | Hitung Hit@K, Precision, Recall, F1 |
| 5 | Komparasi Metode | `tfidf_cosine` vs `svm_assisted`, simpan CSV |
| 6 | Evaluasi Prediksi | Akurasi label amar dari `predictions.csv` |
| 7 | Visualisasi | Bar chart |
| 8 | Error Analysis | Daftar query gagal + rekomendasi perbaikan |

**Output:** `data/eval/retrieval_metrics.csv` · `data/eval/prediction_metrics.csv` · `data/eval/retrieval_and_cm_charts.png` · `data/eval/error_analysis.txt`

---

## Output yang Dihasilkan

Setelah seluruh pipeline selesai dijalankan:

```
data/raw/
  case_001.txt ... case_032.txt     → 32 file teks putusan bersih

data/processed/
  cases.csv                         → 32 baris × ~20 kolom metadata + fitur
  cases.json                        → Versi JSON dengan text_full lengkap

data/eval/
  queries.json                      → 5–10 query uji + ground truth
  retrieval_metrics.csv             → Tabel Accuracy/Precision/Recall/F1 per metode
  retrieval_details.csv             → Detail hit/miss per query
  prediction_metrics.csv            → Akurasi prediksi label amar
  prediction_details.csv            → Detail prediksi vs ground truth per query
  retrieval_charts.png       → Grafik perbandingan model + confusion matrix
  error_analysis.txt                → Laporan kasus gagal + rekomendasi

data/results/
  predictions.csv                   → query_id | predicted_solution | top_5_case_ids

logs/
  cleaning.csv                      → coverage_pct, status (VALID/PERLU CEK) per file
  cleaning.log                      → Log teks pembersihan
  domain_validation.csv             → keyword_hits, is_relevant per kasus

models/
  tfidf_vectorizer.pkl              → Disimpan dengan joblib
  svm_model.pkl                     → LinearSVC tersimpan
  svm_vectorizer.pkl                → Vectorizer SVM tersimpan
```

---

## Contoh Penggunaan Fungsi Utama

Setelah menjalankan `3_retrieval.ipynb`, fungsi `retrieve()` siap digunakan:

```python
# Contoh 1 — Fungsi retrieve() mengembalikan top-5 case_id
query = "gugatan perbuatan melawan hukum penguasaan tanah SHM BPN pembatalan sertifikat"

hasil = retrieve(query, k=5)
print(hasil)
# Output contoh: ['case_012', 'case_007', 'case_023', 'case_031', 'case_005']
```

Setelah menjalankan `4_solution_reuse.ipynb`, fungsi `predict_outcome()` siap digunakan:

```python
# Contoh 2 — Fungsi predict_outcome() mengembalikan teks amar putusan
prediksi = predict_outcome(query)
print(prediksi)
# Output contoh: "Mengadili sendiri: 1. Menolak permohonan kasasi..."
```

**Lima contoh query untuk pengujian manual:**

```python
# Sengketa SHM vs Letter C
q1 = "sengketa kepemilikan tanah sertifikat hak milik letter c desa penggugat pemohon kasasi"

# Gugatan PMH BPN
q2 = "perbuatan melawan hukum penerbitan sertifikat tanah badan pertanahan nasional atr"

# Sengketa Waris Tanah
q3 = "ahli waris tanah warisan pewaris almarhum penguasaan tanpa hak tergugat gugatan"

# Sengketa Akta Jual Beli
q4 = "pembatalan akta jual beli tanah notaris tanpa persetujuan pemilik sah persil"

# Sengketa Girik / Letter C
q5 = "girik letter c tanah persil sengketa batas desa penguasaan pihak ketiga kasasi"

# Jalankan prediksi
for i, q in enumerate([q1, q2, q3, q4, q5], 1):
    print(f"\n--- Query {i} ---")
    print("Retrieval :", retrieve(q, k=5))
    print("Prediksi  :", predict_outcome(q)[:150])
```

---

## Catatan Teknis

### Watermark PDF Mahkamah Agung

PDF dari situs MA RI memiliki watermark tersembunyi berupa potongan teks "Republik Indonesia" yang tersebar di setiap halaman sebagai karakter pendek (`ep`, `gu`, `In`, `do`, `ne`, `si`, `a`, dll). Notebook `1_preprocessing.ipynb` tujuannya melakukan **profiling otomatis** untuk mendeteksi pola noise ini, kemudian menghapusnya.

### Threshold Coverage 80%

Coverage dihitung dengan rumus:

```
coverage = (jumlah kata bersih ÷ jumlah kata mentah) × 100%
```

Dokumen **VALID** jika coverage ≥ 80%. Jika ada dokumen **PERLU CEK**, periksa manual file `.txt`-nya — kemungkinan PDF memiliki format halaman yang tidak standar atau terlalu banyak tabel/gambar.

### SVM Fallback Otomatis

Jika jumlah sampel per label kurang dari 2 (tidak cukup untuk stratifikasi), model SVM tidak dilatih dan sistem otomatis menggunakan cosine similarity murni (`tfidf_cosine`). Pipeline tetap berjalan normal.

### Menambah Dokumen Baru ke Case Base (Retain)

Untuk menambahkan putusan baru:

```bash
# 1. Salin PDF baru ke data/pdf/
# 2. Jalankan ulang dari Tahap 1
jupyter nbconvert --to notebook --execute notebooks/1_preprocessing.ipynb --output notebooks/1_preprocessing.ipynb
jupyter nbconvert --to notebook --execute notebooks/2_representation.ipynb --output notebooks/2_representation.ipynb
jupyter nbconvert --to notebook --execute notebooks/3_retrieval.ipynb --output notebooks/3_retrieval.ipynb
```
---
