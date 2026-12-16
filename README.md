# 🛒 E-Commerce Customer Retention & RFM Analysis (Olist Dataset)

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white)
![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)

## 📌 Latar Belakang & Masalah Bisnis
Olist adalah salah satu ekosistem *marketplace* terbesar di Brasil yang menghubungkan ribuan penjual kecil dengan pembeli di seluruh penjuru negeri. Sepanjang tahun 2017–2018, total pesanan dan pendapatan Olist tumbuh pesat hingga mencapai puncaknya pada *Black Friday* November 2017.

Namun di balik pertumbuhan tersebut, terdapat masalah serius: **perusahaan sangat bergantung pada akuisisi pembeli baru yang mahal, sementara mayoritas pembeli yang sudah datang tidak pernah kembali berbelanja.** 

Proyek ini bertujuan untuk:
1. Mengukur tingkat retensi pelanggan (*Repeat Purchase Rate*) dan membandingkan nilai belanja antara pembeli satu kali dengan pembeli berulang.
2. Menemukan akar masalah ketidakpuasan pelanggan dari sisi pengiriman logistik.
3. Mengelompokkan seluruh pelanggan menggunakan metode **RFM (Recency, Frequency, Monetary)** agar tim pemasaran bisa menyusun strategi promo yang tepat sasaran.

---

## 🛠️ Alur Pengerjaan & Arsitektur Data

Seluruh proses pembersihan dan pemodelan data dilakukan di **PostgreSQL** sebelum dihubungkan ke **Power BI** untuk menjaga akurasi angka dan performa visualisasi:

1. **Data Cleaning & Single Source of Truth (`sql/01_data_cleaning_and_views.sql`):**
   - Menggunakan **CTE (Common Table Expressions)** untuk menjumlahkan pembayaran dan merata-ratakan ulasan per `order_id` terlebih dahulu sebelum digabungkan (*JOIN*), sehingga mencegah perhitungan ganda (*double counting*) akibat pembayaran cicilan atau ulasan lebih dari satu.
   - Memfilter hanya pesanan berstatus `delivered` dan menghitung metrik operasional baru: lama pengiriman aktual (`actual_delivery_days`) serta selisih hari keterlambatan (`delay_days`).
2. **Analisis Bisnis & Segmentasi RFM (`sql/02_business_analysis.sql`):**
   - Menghitung tingkat retensi menggunakan `customer_unique_id` (identitas unik pelanggan).
   - Menggunakan *Window Functions* (`NTILE(4)`) untuk membagi 93.350 pelanggan ke dalam 5 segmen perilaku (*Champions*, *New / Promising*, *At Risk High-Value*, *Regular Customers*, dan *Hibernating / Churned*).
   - Mengelompokkan keterlambatan pengiriman ke dalam 4 kategori untuk melihat dampaknya terhadap *review score*.
3. **Star Schema & DAX di Power BI (`sql/03_dashboard_datamart.sql` & `docs/dax_measures.md`):**
   - Mengekspor tabel fakta transaksi (`vw_dashboard_orders`) dan dimensi pelanggan (`vw_dashboard_customers`) yang dihubungkan lewat relasi *One-to-Many (1:*)*.
   - Membangun ukuran dinamis menggunakan **DAX** (*Total Revenue, Total Orders, AOV, Repeat Purchase Rate, On-Time Delivery Rate*).

---

## 🔍 Temuan Utama (*Key Insights*)

### 1. Krisis "Ember Bocor": 97% Pembeli Hanya Belanja Satu Kali
* Dari **93.350 pelanggan unik**, sebanyak **90.549 orang (97,00%)** adalah *One-Time Buyer* dengan rata-rata nilai belanja (**LTV**) sebesar **R$ 160,76**.
* Sebaliknya, **3,00% pelanggan berulang** (*Repeat* 2,76% dan *Loyal* 0,24%) menghasilkan rata-rata LTV **R$ 291,03 hingga R$ 506,79** (**1,8x hingga 3,1x lebih tinggi**). Mengubah sebagian kecil pembeli baru menjadi pembeli kedua akan berdampak besar pada kenaikan omzet.

### 2. Batas Kesabaran Pembeli Ada pada Keterlambatan > 3 Hari
* Pesanan yang tiba **tepat waktu (~92%)** mendapatkan rating sangat baik (**4,29 / 5,00**).
* Keterlambatan ringan **1–3 hari** masih dimaklumi pembeli dengan rating rata-rata **3,77**.
* Begitu keterlambatan melewati **3 hari (4–7 hari)**, rating langsung terjun bebas ke **2,32**, dan menyentuh **1,73** pada keterlambatan **> 7 hari** (dengan rata-rata waktu tunggu mencapai 42,3 hari).

### 3. Peta Peluang Pelanggan Berdasarkan Segmen RFM
* **New / Promising (48,35% pelanggan | 47,26% total pendapatan):** Kolam terbesar yang berisi 45 ribu lebih pembeli baru (rata-rata terakhir belanja ~110 hari lalu) yang belum melakukan pembelian kedua.
* **At Risk High-Value (12,44% pelanggan | 19,79% total pendapatan):** Sebanyak 11.588 pelanggan bernilai belanja tinggi (rata-rata LTV **R$ 262,69**) yang sudah sekitar 9 bulan (276 hari) tidak bertransaksi lagi.

---

## 💡 Rekomendasi Aksi Bisnis (*Action Plan*)

| Target Masalah / Segmen | Strategi & Aksi Konkret | Tujuan Bisnis |
| :--- | :--- | :--- |
| **Operasional Logistik** *(Terlambat > 3 hari)* | Pasang **sistem peringatan dini di hari ke-3 keterlambatan** untuk mengirim permintaan maaf otomatis + voucher bebas ongkir transaksi berikutnya sebelum pembeli memberi ulasan bintang 1. Evaluasi mitra kurir untuk rute jarak jauh (seperti wilayah Bahia/BA). | Menahan penurunan skor ulasan tetap di atas **3,5** dan menjaga reputasi toko. |
| **New / Promising** *(45.130 pembeli baru)* | Jalankan kampanye **Second-Order Onboarding** dengan mengirim rekomendasi produk relevan di hari ke-14 sampai ke-30 setelah barang pertama tiba. | Menaikkan *Repeat Purchase Rate* dari **3% ke 5%** untuk mendorong pertumbuhan pendapatan organik. |
| **At Risk High-Value** *(11.588 pembeli bernilai tinggi)* | Kirimkan penawaran eksklusif (*cashback* dengan minimum transaksi) melalui email/WhatsApp untuk menarik mereka kembali sebelum benar-benar pindah ke kompetitor. | Menyelamatkan potensi kebocoran pendapatan bernilai **R$ 3,05 juta**. |
| **Champions** *(1.374 pembeli paling setia)* | Berikan hak istimewa berupa akses awal saat promo besar (*Black Friday*) dan program ajak teman (*referral*) tanpa membakar margin lewat diskon besar. | Menjaga loyalitas pelanggan dengan LTV tertinggi (**R$ 344 – R$ 506**). |

---

## 📊 Pratinjau Dashboard Power BI

### Halaman 1: Executive Performance & Delivery Impact
![Halaman 1 Dashboard](Olist%20RFM/Dashboard/page1_executive_overview.png)

### Halaman 2: Customer Retention & RFM Segmentation
![Halaman 2 Dashboard](Olist%20RFM/Dashboard/page2_rfm_segmentation.png)

---

## 📂 Sumber Dataset
Dataset publik yang digunakan dalam proyek ini berasal dari **Brazilian E-Commerce Public Dataset by Olist** (tersedia di [Kaggle](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)).
