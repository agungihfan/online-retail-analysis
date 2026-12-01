# Online Retail Customer & Sales Analysis

Proyek ini menganalisis lebih dari setengah juta data transaksi ritel online berbasis di Inggris (UK) untuk mengidentifikasi pola pertumbuhan penjualan, mengevaluasi performa produk serta ekspansi pasar internasional, memahami tingkat retensi pelanggan (_Cohort Analysis_), dan memetakan segmentasi nilai pelanggan (_RFM Analysis_) sebagai dasar pengambilan keputusan pemasaran yang terukur.

---

## Business Problem

Manajemen membutuhkan pemahaman berbasis data untuk menjawab lima pertanyaan utama bisnis:

1. **Tren & Musiman:** Bagaimana pola pendapatan bulanan sepanjang tahun dan kapan periode puncak (_peak season_) terjadi?
2. **Performa Produk:** Produk apa saja yang menjadi penyumbang _revenue_ tertinggi dibandingkan produk yang paling banyak terjual secara volume?
3. **Ekspansi Pasar:** Seberapa besar ketergantungan bisnis terhadap pasar domestik (UK) dan negara internasional mana yang paling potensial untuk ekspansi?
4. **Perilaku & Retensi Pelanggan:** Pada hari dan jam berapa pelanggan paling aktif bertransaksi, serta berapa persen pelanggan baru yang kembali berbelanja di bulan-bulan berikutnya?
5. **Segmentasi & Pencegahan Churn:** Bagaimana komposisi segmen pelanggan berdasarkan nilai belanjanya (RFM) dan strategi apa yang tepat untuk mempertahankan pelanggan bernilai tinggi sekaligus menekan tingkat pembatalan pesanan (_retur_)?

---

## Dataset & Kamus Data (_Data Dictionary_)

- **Sumber Dataset:** [UCI Machine Learning Repository — Online Retail Dataset](https://archive.ics.uci.edu/dataset/352/online+retail)
- **Ukuran Awal:** `[541.909]` baris transaksi dan `8` kolom (periode transaksi: Desember 2010 – Desember 2011).

| Nama Kolom    | Tipe Data | Deskripsi                                                                                        |
| :------------ | :-------- | :----------------------------------------------------------------------------------------------- |
| `InvoiceNo`   | String    | Nomor unik faktur transaksi (6 digit). Awalan huruf `'C'` menandakan transaksi dibatalkan/retur. |
| `StockCode`   | String    | Kode unik identifikasi setiap produk.                                                            |
| `Description` | String    | Nama atau deskripsi singkat produk.                                                              |
| `Quantity`    | Integer   | Jumlah unit produk yang dibeli per transaksi.                                                    |
| `InvoiceDate` | Datetime  | Tanggal dan waktu terjadinya transaksi.                                                          |
| `UnitPrice`   | Float     | Harga satuan produk dalam mata uang Pound Sterling (`£`).                                        |
| `CustomerID`  | String    | Nomor identifikasi unik setiap pelanggan.                                                        |
| `Country`     | String    | Nama negara tempat tinggal pelanggan.                                                            |

---

## Tools & Teknologi

- **Bahasa Pemrograman:** Python
- **Manipulasi & Analisis Data:** `pandas`, `numpy`
- **Visualisasi Data:** `matplotlib`, `seaborn`, `plotly`
- **Environment & Version Control:** Jupyter Notebook, VS Code, Git & GitHub

---

## Metodologi Analisis

1. **Data Inspection (`01_data_inspection.ipynb`):** Memeriksa dimensi data, tipe variabel, proporsi _missing values_ (25% pada `CustomerID`), baris duplikat, serta anomali nilai negatif/nol pada `Quantity` dan `UnitPrice`.
2. **Data Cleaning & Feature Engineering (`02_data_cleaning.ipynb`):**
   - Menerapkan pendekatan _dual-pipeline_: mempertahankan transaksi tanpa `CustomerID` (_guest checkout_) pada dataset penjualan agar metrik _revenue_ akurat 100%, serta menyaring hanya `CustomerID` valid untuk analisis RFM & Cohort.
   - Menambahkan fitur turunan seperti `TotalRevenue`, `InvoiceTotalValue`, `TimeOfDay`, `MarketType`, `CohortMonth`, dan `CohortIndex`.
3. **Exploratory Data Analysis (`03_eda.ipynb`):** Menganalisis tren musiman, Pareto produk, kontribusi geografis, _heatmap_ jam sibuk, serta deteksi _outlier_ nilai keranjang.
4. **Advanced Analytics (`04_rfm_cohort.ipynb`):** Melakukan skoring kuantil RFM (_Recency, Frequency, Monetary_), analisis matriks retensi _cohort_ bulanan, dan rasio pembatalan produk.

### Data Cleaning Log

| Tahap Pembersihan                                    | Baris Sebelum | Baris Sesudah | Alasan Bisnis / Teknis                                                                        |
| :--------------------------------------------------- | :-----------: | :-----------: | :-------------------------------------------------------------------------------------------- |
| **Raw Dataset**                                      |   `541,909`   |   `541,909`   | Dataset mentah awal dari sumber UCI.                                                          |
| **1. Remove Exact Duplicates**                       |   `541,909`   |  `[536,641]`  | Menghindari _double counting_ pada perhitungan _revenue_ dan volume.                          |
| **2. Remove Cancelled Invoices (`'C'`)**             |  `[536,641]`  |  `[527,390]`  | Faktur berawalan `'C'` adalah pembatalan/retur (dipisahkan untuk analisis retur).             |
| **3. Filter `Quantity > 0` & `UnitPrice > 0`**       |  `[527,390]`  |  `[524,878]`  | Menghapus stok rusak/hilang (`Quantity <= 0`) dan barang gratis/error (`UnitPrice <= 0`).     |
| **4. Remove Non-Product StockCodes**                 |  `[524,878]`  |  `[522,714]`  | Memisahkan biaya non-barang (`POST`, `BANK CHARGES`, `D`, `M`) agar fokus ke performa produk. |
| **5. Filter Valid `CustomerID` (Cabang RFM/Cohort)** |  `[522,714]`  |  `[391,203]`  | Mengeluarkan transaksi _guest_ khusus untuk dataset pelacakan identitas pelanggan.            |

---

## Key Findings & Visualisasi

### 1. Lonjakan Musiman Tajam di Kuartal Keempat (Sep–Nov)

![Monthly Revenue Trend](images/01_monthly_revenue_trend.png)

- Pendapatan menunjukkan tren pertumbuhan konsisten sejak pertengahan tahun dan melonjak tajam pada periode **September hingga November** menjelang musim liburan akhir tahun.

### 2. Dominasi Pasar UK & Potensi Ekspansi Eropa Barat

![Revenue by Country](images/03_revenue_by_country.png)

- **United Kingdom** menyumbang lebih dari **80%** total pendapatan perusahaan. Di luar UK, pasar internasional dipimpin oleh **Belanda (Netherlands), EIRE (Irlandia), Jerman, dan Prancis** sebagai target utama ekspansi logistik dan pemasaran.

### 3. Pola Transaksi Berkarakteristik Pembeli Grosir (B2B)

![Transaction Heatmap](images/04_transaction_heatmap.png)

- Aktivitas pesanan memuncak pada **Senin–Kamis pukul 10:00–15:00** dan sangat sepi di akhir pekan, yang mengindikasikan mayoritas pelanggan adalah pelaku bisnis/grosir (_wholesaler_) dibandingkan pembeli ritel individu.

### 4. Penurunan Tajam Retensi Setelah Bulan Pertama

![Cohort Retention Heatmap](images/07_cohort_retention_heatmap.png)

- Rata-rata hanya sekitar **20–25%** pelanggan baru yang kembali berbelanja pada bulan ke-2. Namun, pelanggan yang berhasil melewati bulan ke-3 cenderung memiliki tingkat retensi yang stabil di bulan-bulan berikutnya.

### 5. Konsentrasi Revenue pada Segmen Champions & Loyal

![RFM Segmentation](images/06_rfm_segmentation.png)

- Segmen **Champions** dan **Loyal** merupakan tulang punggung pendapatan perusahaan dengan frekuensi belanja tinggi, sementara porsi besar pelanggan berada di segmen **At Risk** dan **Lost** yang membutuhkan intervensi reaktivasi.

---

## Rekomendasi Bisnis (_Actionable Recommendations_)

1. **Kesiapan Stok & Kampanye Q4 (Agustus–November):** Tingkatkan kapasitas inventaris untuk produk _Top 10 Revenue_ dan _Top 10 Quantity_ mulai akhir Agustus, serta tawarkan paket _bundling_ antara produk laris berharga murah dengan produk bermargin tinggi.
2. **Program Onboarding 30 Hari Pertama:** Karena penurunan retensi terbesar terjadi setelah bulan pertama, kirimkan penawaran otomatis (_second-purchase voucher_ dengan masa berlaku 30 hari) segera setelah transaksi pertama pelanggan baru selesai.
3. **Strategi Pemasaran Terdiferensiasi Berdasarkan Segmen RFM:**
   - **Champions:** Berikan akses _early-bird_ untuk produk baru dan program _referral_ B2B (hindari perang diskon karena segmen ini tidak sensitif harga).
   - **Loyal:** Terapkan program poin loyalitas berjenjang dan penawaran _upselling_ volume pembelian.
   - **At Risk & Lost:** Jalankan kampanye _email win-back_ terpersonalisasi dengan insentif batas waktu khusus bagi pelanggan dengan historis nilai transaksi besar.
4. **Audit Kualitas Produk Berisiko Retur Tinggi:** Lakukan pengecekan ulang pada kualitas kemasan, ketepatan deskripsi, dan kontrol kualitas untuk produk yang masuk daftar rasio pembatalan tertinggi guna menekan biaya operasional retur.

---

## Cara Menjalankan Proyek Secara Lokal

1. **Clone repositori ini:**

   ```bash
   git clone https://github.com
   cd online-retail-analysis
   ```

2. **Buat dan aktifkan _virtual environment_:**

   ```bash
   python -m venv .venv
   # Windows:
   .\.venv\Scripts\Activate.ps1
   # Mac / Linux:
   source .venv/bin/activate
   ```

3. **Instal seluruh _dependencies_:**

   ```bash
   pip install -r requirements.txt
   ```

4. **Siapkan dataset mentah:**
   - Unduh dataset dari [UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/352/online+retail) dan simpan sebagai `data/raw/online_retail_raw.xlsx`.

5. **Jalankan Jupyter Notebook secara berurutan:**
   1. `notebooks/01_data_inspection.ipynb` — Inspeksi kualitas & struktur data mentah
   2. `notebooks/02_data_cleaning.ipynb` — Pembersihan data, pembuatan _cleaning log_, dan _feature engineering_
   3. `notebooks/03_eda.ipynb` — Eksplorasi data visual & ekstraksi grafik
   4. `notebooks/04_rfm_cohort.ipynb` — Segmentasi pelanggan RFM, _Cohort Heatmap_, dan analisis pembatalan

---

## Struktur Folder

```text
online-retail-analysis/
├── data/
│   ├── raw/            # Dataset mentah asli (read-only) & dokumentasi sumber
│   └── processed/      # Hasil data cleaning log & tabel fitur pelanggan (RFM)
├── notebooks/
│   ├── 01_data_inspection.ipynb
│   ├── 02_data_cleaning.ipynb
│   ├── 03_eda.ipynb
│   └── 04_rfm_cohort.ipynb
├── sql/                # Kumpulan query SQL untuk analisis transaksi & RFM
├── images/             # Grafik visualisasi resolusi tinggi (300 DPI)
├── requirements.txt    # Daftar library Python yang digunakan
├── .gitignore          # Pengecualian file besar & environment lokal
└── README.md           # Dokumentasi utama proyek
```

---

## Kontak

**LinkedIn** [https://www.linkedin.com/in/agung-ihfan-julianto/]

- **GitHub:** [https://github.com/agungihfan]
