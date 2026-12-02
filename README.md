# UAS Business Intelligence Dashboard — Zalora Scraping Data

Proyek ini merupakan penyelesaian tugas UAS Business Intelligence menggunakan data produk Zalora hasil *scraping* sebanyak **1.044 baris**, diolah dengan **Star Schema**, **Power Pivot**, **DAX Measures**, dan divisualisasikan secara interaktif di Microsoft Excel (`UAS_BI_Zalora.xlsx`).

## Struktur Data & Pemodelan
- **Tabel Fakta:** `Fakta_Produk_Zalora`
- **Tabel Dimensi (Relasi `1:*`):**
  - `Dim_Brand`
  - `Dim_Promo`
  - `Dim_Produk`

## DAX Measures Utama
- `Total Produk`
- `Rata-Rata Harga Jual`
- `Rata-Rata Diskon (%)`
- `Total Potongan Harga`
- *(serta metrik perbandingan harga asli dan harga jual)*

## Fitur Dashboard (`Dashboard` & `Pivot_Helper`)
- **KPI Cards:** Terhubung dinamis ke tabel pivot ringkasan di `Pivot_Helper`.
- **Visualisasi:** Volume produk per *brand*, perbandingan harga asli vs harga jual, rata-rata diskon per *brand*, serta distribusi kampanye/promo.
- **Slicer Interaktif:** `Brand`, `Tipe_Campaign`, `Info_Promo`, dan `Syarat_Promo` yang sudah dihubungkan melalui *Report Connections*.

## Catatan Kualitas Data (*Scraping*)
Karena bersumber dari data *scraping*, terdapat beberapa kondisi bawaan seperti nilai kosong/nol pada harga asli *brand* tertentu serta nilai `(blank)` pada atribut kampanye promo yang perlu diperhatikan saat interpretasi hasil.
