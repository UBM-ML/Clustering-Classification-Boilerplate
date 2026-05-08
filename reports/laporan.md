# Laporan Praktikum: Klasifikasi & Klastering — Telco Customer Churn

> Isi semua bagian. Boleh menambahkan grafik (taruh PNG di `reports/figures/` lalu embed dengan `![](figures/nama.png)`).

**Kelompok:** _____

**Anggota:**

| No | Nama | NIM | Peran utama |
|---:|---|---|---|
| 1 |   |   |   |
| 2 |   |   |   |
| 3 |   |   |   |
| 4 |   |   |   |

**Link notebook Colab (read-only / shared):** _____

---

## 1. Ringkasan EDA

> 3–5 kalimat. Sebutkan: ukuran data, distribusi target, 2–3 fitur yang menurut Anda paling diskriminatif, dan satu *pitfall* yang Anda temukan.

_____

---

## 2. Hasil Klastering (Part A)

### 2.1 Algoritma & Hyperparameter

- **KMeans**: K = ___ (alasan singkat: ___)
- **Algoritma pembanding**: ___ (DBSCAN / Agglomerative / lainnya)

### 2.2 Metrik

| Algoritma | Silhouette Score | Catatan |
|---|---:|---|
| KMeans (K=___) |   |   |
| _Pembanding_ |   |   |

### 2.3 Persona Tiap Cluster

| Cluster | Nama Persona | Karakteristik utama (3 fitur kunci) |
|:---:|---|---|
| 0 | _e.g. "Loyal Premium"_ | tenure tinggi, kontrak 2 tahun, charges tinggi |
| 1 |   |   |
| 2 |   |   |
| ... |   |   |

### 2.4 Insight Bisnis

> 2–3 kalimat: jika Anda manajer marketing, tindakan apa yang akan Anda ambil untuk masing-masing persona?

_____

---

## 3. Hasil Klasifikasi (Part B)

### 3.1 Tabel Metrik (di test set)

| Model | Accuracy | Precision (churn=1) | Recall (churn=1) | F1 (churn=1) | ROC-AUC |
|---|---:|---:|---:|---:|---:|
| Logistic Regression |   |   |   |   |   |
| Random Forest |   |   |   |   |   |

### 3.2 Model Pilihan untuk Produksi

**Pilihan:** _____

**Alasan (referensikan metrik & konteks bisnis churn):**

_____

### 3.3 Diskusi Trade-off

> Bandingkan dari sisi: interpretability, training time, performa, kebutuhan preprocessing.

_____

---

## 4. Hasil Integrasi (Part C)

### 4.1 Tabel Perbandingan

| Konfigurasi | F1 (churn=1) | ROC-AUC | Δ vs baseline |
|---|---:|---:|---:|
| Random Forest (Part B) |   |   | — |
| Random Forest + cluster ID |   |   |   |

### 4.2 Interpretasi

> Apakah cluster ID membantu? Jika ya, kenapa? Jika tidak, kenapa? (Hint: lihat `feature_importances_` model RF+cluster.)

_____

### 4.3 Risiko Data Leakage

> Sebutkan minimal 2 risiko leakage yang masih mungkin terjadi di pipeline ini, dan bagaimana cara mitigasinya.

1. _____
2. _____

---

## 5. Refleksi Akhir

> Jawab **minimal 3 dari 5** pertanyaan di sel terakhir notebook.

1. _____

2. _____

3. _____

---

## 6. Pembagian Tugas

| Anggota | Kontribusi konkret |
|---|---|
|   |   |
|   |   |
|   |   |
|   |   |

---

## 7. Daftar Referensi

> Tutorial, dokumentasi, atau artikel yang digunakan tim. Cukup link + 1 baris kenapa dipakai.

- _____
- _____
