# Campaign Marketing Performance Dashboard

![Dashboard Preview](images/dashboard-preview.png)

## 1. Project Overview

Proyek ini menganalisis performa kampanye pemasaran **Kopi Kenangan** selama periode Januari–Desember 2025. Tujuan utama proyek adalah mengevaluasi efektivitas biaya pemasaran, pendapatan yang dihasilkan, efisiensi setiap kampanye, serta perjalanan pelanggan dari tahap melihat iklan hingga melakukan penukaran voucher.

Proses pengolahan data dilakukan menggunakan **Microsoft Excel**, sedangkan dashboard interaktif dibuat menggunakan **Google Looker Studio**.

Proyek ini bertujuan menjawab beberapa pertanyaan utama:

- Berapa total pendapatan yang dihasilkan dari seluruh kampanye?
- Berapa total biaya aktual yang dikeluarkan?
- Seberapa efektif biaya pemasaran dalam menghasilkan pendapatan?
- Bagaimana perkembangan pendapatan setiap bulan?
- Kampanye mana yang menghasilkan pendapatan dan ROAS tertinggi?
- Bagaimana performa marketing funnel?
- Kampanye mana yang memiliki tingkat konversi tertinggi?

---

## 2. Dataset

Dataset berisi data performa kampanye pemasaran Kopi Kenangan selama tahun 2025.

Setelah proses data cleaning, dataset memiliki:

- **1.200 baris data**
- **12 kolom**
- **10 jenis kampanye**
- **10 kota**
- **6 jenis produk**
- **5 saluran pemasaran**

### Kolom Dataset

| Kolom | Keterangan |
|---|---|
| Month | Bulan pelaksanaan kampanye |
| Campaign_Name | Nama kampanye pemasaran |
| City | Kota tempat kampanye dijalankan |
| Product | Produk yang dipromosikan |
| Campaign_Channel | Saluran pemasaran yang digunakan |
| Budget_IDR | Anggaran awal kampanye |
| Actual_Spend_IDR | Biaya aktual kampanye |
| Impressions | Jumlah iklan ditampilkan |
| Clicks | Jumlah klik yang diperoleh |
| Vouchers_Distributed | Jumlah voucher yang dibagikan |
| Vouchers_Redeemed | Jumlah voucher yang ditukarkan |
| Campaign_Revenue_IDR | Pendapatan yang dihasilkan kampanye |

---

## 3. Cleaning Process

Proses data cleaning dilakukan menggunakan Microsoft Excel agar data siap dianalisis dan divisualisasikan.

### 1. Menghapus Data Duplikat

Data mentah memiliki beberapa baris yang tercatat lebih dari satu kali. Fitur **Remove Duplicates** digunakan untuk menghapus 60 baris duplikat sehingga jumlah data akhir menjadi 1.200 baris.

### 2. Standardisasi dan Cleaning Teks

Teks dibersihkan dari spasi tambahan, perbedaan kapitalisasi, dan karakter yang tidak diperlukan.

Contoh:

- ` jakarta ` menjadi `Jakarta`
- `PAYDAY PROMO` menjadi `Payday Promo`
- ` instagram ` menjadi `Instagram`

### 3. Memecah Satu Kolom Menjadi Beberapa Kolom

Pada data mentah, beberapa informasi masih digabungkan dalam satu kolom `Campaign_Info`.

Kolom tersebut kemudian dipisahkan menjadi:

- Campaign Name
- City
- Product
- Campaign Channel

Pemisahan dilakukan menggunakan fitur **Text to Columns** di Excel.

### 4. Memperbaiki Tipe Data

Tipe data diperbaiki agar dapat dihitung dan dianalisis dengan benar.

Perbaikan yang dilakukan meliputi:

- Kolom bulan diubah menjadi tipe tanggal.
- Kolom budget, actual spend, dan revenue diubah menjadi angka.
- Simbol mata uang dan pemisah angka dihapus.
- Kolom impressions, clicks, dan voucher diubah menjadi bilangan bulat.

### 5. Menyeragamkan Teks Menggunakan Replace

Fitur **Find and Replace** digunakan untuk menyeragamkan singkatan dan penamaan kategori.

Contoh:

- `IG` menjadi `Instagram`
- `Instagram Ads` menjadi `Instagram`
- `JKT` menjadi `Jakarta`
- `Jogja` menjadi `Yogyakarta`
- `B2G1` menjadi `Buy 2 Get 1`

---

## 4. KPI dan Pertanyaan Bisnis

### KPI Summary

| KPI | Pertanyaan | Hasil |
|---|---|---:|
| Total Campaign Revenue | Berapa total pendapatan dari seluruh kampanye? | **Rp48,74 miliar** |
| Total Actual Spend | Berapa total biaya aktual yang dikeluarkan? | **Rp17,95 miliar** |
| ROAS | Berapa pendapatan yang diperoleh dari setiap Rp1 biaya pemasaran? | **2,72x** |
| Voucher Redemption Rate | Berapa persentase voucher yang berhasil ditukarkan? | **28,07%** |

### Rumus KPI

```text
ROAS = Total Campaign Revenue / Total Actual Spend

Voucher Redemption Rate =
Vouchers Redeemed / Vouchers Distributed × 100%
