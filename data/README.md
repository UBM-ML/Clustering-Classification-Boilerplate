# Dataset: Telco Customer Churn

Dataset ini berisi data **7.043 pelanggan** layanan telekomunikasi, dengan target biner `Churn` (Yes/No).

## Cara Mendapatkan

### Opsi 1 — Kaggle (paling reliable)

1. Buka <https://www.kaggle.com/datasets/blastchar/telco-customer-churn>.
2. Login → klik **Download** (perlu akun Kaggle gratis).
3. Ekstrak ZIP. File asli: `WA_Fn-UseC_-Telco-Customer-Churn.csv`.
4. **Rename** menjadi `Telco-Customer-Churn.csv` (opsional tapi direkomendasikan).
5. **Upload ke Colab**: panel kiri Colab → ikon **Files** (folder) → klik **Upload to session storage** → pilih CSV.

### Opsi 2 — URL fallback

Notebook akan otomatis mencoba memuat dari URL mirror jika file lokal tidak ditemukan. Jika fallback ini gagal (mirror down), kembali ke Opsi 1.

## ⚠️ JANGAN Commit CSV ke Repo

File CSV sudah otomatis di-ignore oleh `.gitignore`. Repo Classroom Anda harus **bersih** dari file dataset. Yang disimpan di Git hanyalah notebook + laporan.

## Deskripsi Fitur

| Kolom              | Tipe       | Deskripsi |
|---|---|---|
| `customerID`       | string     | ID unik pelanggan — **drop** sebelum modeling |
| `gender`           | kategori   | Female / Male |
| `SeniorCitizen`    | biner      | 1 jika lansia |
| `Partner`          | kategori   | Yes / No |
| `Dependents`       | kategori   | Yes / No |
| `tenure`           | numerik    | Lama berlangganan (bulan), 0–72 |
| `PhoneService`     | kategori   | Yes / No |
| `MultipleLines`    | kategori   | Yes / No / No phone service |
| `InternetService`  | kategori   | DSL / Fiber optic / No |
| `OnlineSecurity`   | kategori   | Yes / No / No internet service |
| `OnlineBackup`     | kategori   | idem |
| `DeviceProtection` | kategori   | idem |
| `TechSupport`      | kategori   | idem |
| `StreamingTV`      | kategori   | idem |
| `StreamingMovies`  | kategori   | idem |
| `Contract`         | kategori   | Month-to-month / One year / Two year |
| `PaperlessBilling` | kategori   | Yes / No |
| `PaymentMethod`    | kategori   | 4 jenis pembayaran |
| `MonthlyCharges`   | numerik    | Biaya bulanan (USD) |
| `TotalCharges`     | numerik*   | Total biaya — **⚠️ pitfall**: dtype object karena ada nilai `" "` (spasi) |
| **`Churn`**        | **target** | **Yes / No** — yang akan diprediksi |

\* `TotalCharges` perlu dikonversi `pd.to_numeric(..., errors="coerce")` lalu di-handle NaN-nya.

## Karakteristik Dataset

- **Imbalanced**: hanya ~26.5% pelanggan churn — wajib pakai metrik selain accuracy & `stratify=y` saat split.
- **Mix tipe fitur**: 3 numerik + 17 kategorik → pakai `pd.get_dummies()` atau `OneHotEncoder`.
- **Tidak ada missing eksplisit** kecuali 11 baris di `TotalCharges` (yang aslinya berupa spasi).
