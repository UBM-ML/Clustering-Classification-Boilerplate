# Klasifikasi & Klastering — Telco Customer Churn

> Template praktikum kelompok untuk mata kuliah **Machine Learning**, S-1 Teknik Informatika.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/REPLACE-USERNAME/REPLACE-REPO/blob/main/notebooks/main.ipynb)

> ⚠️ **Setelah fork via GitHub Classroom**, ganti `REPLACE-USERNAME/REPLACE-REPO` di badge di atas sesuai path repo tim Anda.

---

## Konteks

Anda akan menerapkan **klastering** dan **klasifikasi** pada dataset realistis (Telco Customer Churn, 7.043 pelanggan), lalu **menggabungkan keduanya**:

1. **Part A — Klastering**: segmentasi pelanggan dengan KMeans + 1 algoritma pembanding.
2. **Part B — Klasifikasi**: prediksi churn dengan Logistic Regression + Random Forest.
3. **Part C — Integrasi**: pakai cluster ID dari Part A sebagai fitur tambahan untuk Part B, lalu refleksi soal data leakage & manfaat praktis.

## Cara Mengerjakan

1. **Accept assignment** lewat link GitHub Classroom dari dosen → otomatis dibuatkan repo tim.
2. Buka [`notebooks/main.ipynb`](notebooks/main.ipynb) di repo tim, klik tombol **Open in Colab**.
3. Di Colab, pilih `File > Save a copy in GitHub` ke repo tim (branch `main`).
4. Kerjakan setiap sel berlabel `# TODO` **secara berurutan**. Jangan hapus sel markdown panduan.
5. Lengkapi laporan di [`reports/laporan.md`](reports/laporan.md).
6. Pastikan commit terakhir berhasil di-push **sebelum deadline**.

> 💡 Karena Colab sudah menyertakan semua library yang dibutuhkan, [`requirements.txt`](requirements.txt) hanya berguna untuk yang menjalankan lokal di Jupyter.

## Struktur Repo

```
.
├── notebooks/
│   └── main.ipynb           # Notebook utama — ini yang dikerjakan
├── data/
│   └── README.md            # Petunjuk download dataset (jangan commit CSV)
├── reports/
│   └── laporan.md           # Template laporan
├── requirements.txt         # Dependensi (untuk Jupyter lokal)
├── .gitignore
└── README.md
```

## Aturan Penting

- **Reproducibility**: gunakan `random_state=42` di SETIAP fungsi yang memerlukannya (`train_test_split`, `KMeans`, `LogisticRegression`, `RandomForestClassifier`, dll.). Variabel `RANDOM_STATE` sudah disediakan di notebook.
- **Anti data leakage**: scaling, klastering, dan model HARUS di-`fit` hanya pada data training. Pada data test gunakan `.transform()` / `.predict()`.
- **Dataset jangan di-commit**: file CSV sudah masuk `.gitignore`. Lihat [`data/README.md`](data/README.md).
- **Plagiarisme** antar kelompok = **nilai 0** untuk semua anggota.

## Rubrik Penilaian (Total 100)

| Bagian | Poin | Kriteria utama |
|---|---:|---|
| EDA & Preprocessing | 15 | Cek struktur, handle `TotalCharges`, encoding, train-test split dengan stratify |
| Part A — Klastering | 25 | Pemilihan K (elbow + silhouette), 2 algoritma, **persona** tiap cluster, visualisasi PCA |
| Part B — Klasifikasi | 25 | 2 model, evaluasi **bukan hanya accuracy** (precision/recall/F1/ROC-AUC), interpretasi |
| Part C — Integrasi | 20 | Implementasi tanpa leakage, perbandingan metrik, refleksi |
| Laporan & Refleksi | 15 | Kelengkapan `reports/laporan.md`, kualitas argumentasi |

**Bonus (+5)**: hyperparameter tuning dengan `GridSearchCV` atau `RandomizedSearchCV` di Part B.

## FAQ Singkat

**Q: Berapa anggota per kelompok?** 3–4 orang.

**Q: Boleh pakai library di luar yang ada di `requirements.txt`?** Boleh, tetapi tambahkan ke `requirements.txt` Anda dan beri komentar singkat alasannya di sel Setup.

**Q: Notebook saya error di sel load dataset.** Lihat [`data/README.md`](data/README.md) — biasanya cukup upload CSV manual ke Colab.

**Q: Apa yang dinilai dari Colab vs GitHub?** Yang dinilai adalah **commit terakhir di repo GitHub Classroom** sebelum deadline. Notebook Colab cukup di-save ke GitHub.

---

## Untuk Dosen / Asisten

Template ini cocok untuk **3 sesi praktikum (90 menit/sesi)**:

- **Sesi 1**: Setup + EDA + Preprocessing + Part A.1–A.3 (KMeans + pemilihan K).
- **Sesi 2**: Part A.4–A.6 (alternatif algoritma + persona + PCA) + Part B (klasifikasi).
- **Sesi 3**: Part C (integrasi + refleksi anti-leakage) + presentasi singkat per kelompok.

Distribusikan via [GitHub Classroom](https://classroom.github.com/) sebagai **template repository**, set sebagai *individual assignment* tetapi izinkan team formation, atau gunakan *group assignment*.
