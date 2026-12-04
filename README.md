# Analisis Pola Penjualan Produk 212 Mart
### Menggunakan Metode K-Means Clustering dan Analisis Pareto

Proyek ini merupakan proyek mata kuliah **Data Mining** yang bertujuan menganalisis pola penjualan produk 212 Mart selama periode **1–31 Agustus 2026**. Analisis dilakukan menggunakan statistika deskriptif, **K-Means Clustering**, **Analisis Pareto**, serta integrasi hasil kedua metode untuk memberikan gambaran mengenai karakteristik dan prioritas pengelolaan persediaan.

## Daftar Isi
- [Gambaran Umum](#gambaran-umum)
- [Tujuan Analisis](#tujuan-analisis)
- [Dataset](#dataset)
- [Metode dan Tahapan Analisis](#metode-dan-tahapan-analisis)
- [Teknologi yang Digunakan](#teknologi-yang-digunakan)
- [Hasil Utama](#hasil-utama)
- [Rekomendasi](#rekomendasi)
- [Cara Menjalankan Notebook](#cara-menjalankan-notebook)
- [Struktur Repository](#struktur-repository)
- [Keterbatasan Analisis](#keterbatasan-analisis)
- [Tim Penyusun](#tim-penyusun)

## Gambaran Umum

Data transaksi penjualan dapat dimanfaatkan untuk memahami perbedaan pola penjualan antarproduk. Dalam pengelolaan persediaan, setiap produk tidak selalu perlu mendapatkan prioritas yang sama karena terdapat produk yang terjual rutin, produk yang terjual dalam jumlah besar tetapi hanya sesekali, serta produk dengan kontribusi penjualan relatif rendah.

Proyek ini menggunakan dua pendekatan yang saling melengkapi:

1. **K-Means Clustering** untuk mengelompokkan produk berdasarkan karakteristik aktivitas penjualannya.
2. **Analisis Pareto** untuk mengelompokkan produk berdasarkan kontribusi total kuantitas penjualan (QTY).

Hasil kedua metode kemudian diintegrasikan agar prioritas produk dapat ditinjau dari pola aktivitas sekaligus kontribusi penjualannya.

## Tujuan Analisis

- Mengidentifikasi karakteristik dan pola penjualan produk selama Agustus 2026.
- Mengelompokkan produk berdasarkan rata-rata QTY harian, persentase hari aktif, dan *Coefficient of Variation* (CV).
- Mengklasifikasikan produk menggunakan alternatif Pareto ABC, ABCD, dan ABCDE.
- Membandingkan alternatif klasifikasi Pareto menggunakan *Adjusted Mutual Information* (AMI).
- Mengintegrasikan hasil clustering dan Pareto sebagai bahan pertimbangan pengelolaan persediaan.

## Dataset

Dataset yang digunakan merupakan catatan penjualan 212 Mart pada periode **1–31 Agustus 2026**.

| Keterangan | Jumlah |
|---|---:|
| Jumlah baris pengamatan | 23.500 |
| Jumlah variabel | 7 |
| Kode produk unik | 4.022 |
| Nama produk unik | 3.946 |
| Total QTY tercatat | 40.726 unit |
| Periode pengamatan | 1–31 Agustus 2026 |

### Variabel Dataset

| Variabel | Keterangan |
|---|---|
| `KODE` | Kode identifikasi produk |
| `NAMA STOCK` | Nama atau deskripsi produk |
| `DEPT` | Departemen atau kategori besar produk |
| `KEL` | Kelompok produk yang lebih spesifik |
| `SUPPLIER` | Kode atau nama pemasok |
| `QTY` | Jumlah unit produk yang terjual pada pencatatan |
| `TANGGAL` | Tanggal pencatatan penjualan |

> **Catatan:** File dataset tidak disertakan dalam repository ini. Siapkan file data Excel secara terpisah sebelum menjalankan notebook dan unggah ketika diminta oleh Google Colab.

## Metode dan Tahapan Analisis

### 1. Preprocessing Data

Tahap preprocessing dilakukan untuk memeriksa kualitas dan konsistensi data, meliputi:

- Pemeriksaan *missing value*.
- Pemeriksaan baris duplikat.
- Pembersihan spasi dan penyeragaman huruf pada variabel kategorik.
- Penyesuaian tipe data, khususnya `KODE`, `QTY`, dan `TANGGAL`.
- Validasi nilai QTY dan pemeriksaan nilai ekstrem.
- Pembentukan dataset akhir untuk analisis berikutnya.

Data tidak memiliki *missing value*. Ditemukan 5.862 baris yang terindikasi duplikat (24,94%), tetapi baris tersebut tidak langsung dihapus karena tidak tersedia nomor transaksi unik untuk memastikan apakah pencatatan yang sama merupakan duplikasi kesalahan atau penjualan yang sah. Pemeriksaan IQR juga tidak digunakan sebagai dasar penghapusan otomatis karena Q1 dan Q3 sama-sama bernilai 1 sehingga IQR = 0.

### 2. Statistika Deskriptif dan Tren Penjualan

Analisis deskriptif digunakan untuk memahami distribusi QTY, meliputi jumlah pencatatan, total QTY, rata-rata, median, modus, standar deviasi, varians, nilai minimum, maksimum, dan kuartil.

Analisis tren dilakukan dengan mengamati total QTY harian selama periode pengamatan serta membandingkan rata-rata QTY berdasarkan hari dalam seminggu.

### 3. Pembentukan Fitur Produk

Data penjualan diringkas pada tingkat produk berdasarkan kombinasi `KODE` dan `NAMA STOCK`. QTY dijumlahkan untuk setiap produk pada setiap tanggal, kemudian disusun menjadi matriks produk-harian selama 31 hari. Hari tanpa penjualan diisi dengan 0.

Tiga fitur yang digunakan dalam K-Means adalah:

| Fitur | Definisi | Makna |
|---|---|---|
| `Rata_QTY_Harian` | Total QTY produk dibagi 31 hari | Tingkat atau volume penjualan harian |
| `Persentase_Hari_Aktif` | Jumlah hari produk terjual dibagi 31, dikali 100% | Frekuensi aktivitas penjualan |
| `CV_Penjualan` | Standar deviasi sampel QTY harian dibagi rata-rata QTY harian, dikali 100% | Variasi penjualan relatif terhadap rata-ratanya |

`Total_QTY` digunakan untuk analisis Pareto, sedangkan `Hari_Aktif` digunakan sebagai informasi pendukung pengurutan produk.

### 4. K-Means Clustering

Sebelum clustering, fitur ditransformasi menggunakan `log1p` untuk mengurangi kemencengan distribusi, kemudian distandardisasi menggunakan Z-score.

Jumlah cluster dievaluasi pada K = 2 sampai K = 8 menggunakan:
- **Inertia / Elbow Method**, untuk melihat penurunan variasi dalam cluster.
- **Silhouette Score**, untuk mengevaluasi kualitas pemisahan cluster.
- Ukuran dan profil masing-masing cluster.
- Uji kestabilan menggunakan *Adjusted Rand Index* (ARI) pada beberapa nilai seed.

Model akhir menggunakan **K = 5**.

### 5. Analisis Pareto

Produk diurutkan berdasarkan `Total_QTY` dari terbesar hingga terkecil. Selanjutnya dihitung persentase kontribusi dan persentase kumulatif setiap produk.

Tiga alternatif klasifikasi yang dibandingkan adalah:

| Model | Batas kumulatif | Kategori |
|---|---|---|
| ABC | 80% dan 95% | A, B, C |
| ABCD | 70%, 85%, dan 95% | A, B, C, D |
| ABCDE | 50%, 70%, 85%, dan 95% | A, B, C, D, E |

Kategori ditentukan berdasarkan persentase kumulatif sebelum kontribusi produk ditambahkan. Dengan demikian, produk yang menyebabkan batas kumulatif terlampaui tetap dimasukkan ke kategori sebelumnya.

### 6. Perbandingan dan Integrasi

Alternatif Pareto dibandingkan menggunakan **Adjusted Mutual Information (AMI)** untuk menilai kesesuaian kategori Pareto dengan hasil K-Means. Model Pareto yang dipilih kemudian diintegrasikan dengan hasil clustering berdasarkan identitas produk (`KODE` dan `NAMA STOCK`).

Integrasi disajikan melalui tabulasi silang jumlah produk dan kontribusi QTY untuk setiap kombinasi cluster dan kategori Pareto.

## Teknologi yang Digunakan

- **Python**
- **Google Colab**
- **Pandas** – pengolahan dan manipulasi data
- **NumPy** – komputasi numerik
- **Matplotlib** dan **Seaborn** – visualisasi data
- **Scikit-learn** – standardisasi, K-Means, PCA, Silhouette Score, ARI, dan AMI

## Hasil Utama

### Statistik Penjualan

| Indikator | Hasil |
|---|---:|
| Jumlah pencatatan | 23.500 |
| Total QTY | 40.726 unit |
| Rata-rata QTY per pencatatan | 1,73 unit |
| Median | 1 unit |
| Modus | 1 unit |
| Standar deviasi | 7,67 unit |
| QTY minimum | 1 unit |
| QTY maksimum | 600 unit |

Sebanyak **82,20%** pencatatan memiliki QTY sebesar 1 unit. Sementara itu, 11 pencatatan dengan QTY minimal 100 unit menyumbang sekitar 7,34% dari total QTY.

### Hasil K-Means

Model dengan **5 cluster** dipilih dengan Silhouette Score rata-rata sebesar **0,6517**. Hasil pengelompokan menunjukkan perbedaan karakteristik aktivitas penjualan antarproduk.

- **Cluster 2 dan Cluster 4** merupakan kelompok penting dari sisi kontribusi penjualan. Keduanya mencakup 346 produk (8,60%) dan menyumbang 63,38% total QTY.
- Cluster 2 memiliki rata-rata QTY harian tertinggi, yaitu 11,05 unit, dengan persentase hari aktif 69,53%.
- Cluster 1 memiliki aktivitas penjualan sangat rendah; rata-rata persentase hari aktifnya 3,23% atau sekitar satu hari selama periode pengamatan.

Silhouette Score rata-rata perlu dibaca bersama nilai silhouette tiap cluster. Pemisahan cluster 2 dan cluster 4 relatif lebih lemah dibandingkan kelompok produk yang sangat jarang terjual.

### Hasil Pareto ABCDE

| Kategori | Jumlah produk | Persentase produk | Kontribusi QTY |
|---|---:|---:|---:|
| A | 123 | 3,06% | 50,05% |
| B | 369 | 9,17% | 19,96% |
| C | 776 | 19,29% | 15,00% |
| D | 1.191 | 29,61% | 9,99% |
| E | 1.563 | 38,86% | 5,00% |
| **Total** | **4.022** | **100%** | **100%** |

Kategori A hanya mencakup 3,06% produk, tetapi memberikan kontribusi sekitar 50,05% dari total QTY. Sebaliknya, kategori E mencakup 38,86% produk dengan kontribusi sebesar 5,00%.

Model ABCDE dipilih untuk integrasi karena memberikan pembagian kategori yang lebih terperinci dan berguna untuk penentuan prioritas persediaan. Nilai AMI model ABCD dan ABCDE berdekatan (selisih 0,0036), sehingga pemilihan ABCDE bukan didasarkan pada perbedaan AMI yang tegas.

### Temuan Departemen dan Supplier

- Departemen **MINUMAN** memberikan kontribusi QTY terbesar, yaitu 10.636 unit atau sekitar 26,12%.
- Supplier **CNS** menempati posisi pertama dengan total QTY 5.105 unit.
- Sepuluh supplier teratas menyumbang sekitar 54,60% dari total QTY.

## Rekomendasi

Berdasarkan hasil analisis, beberapa rekomendasi pengelolaan persediaan yang dapat dipertimbangkan adalah:

1. **Prioritaskan produk dengan kontribusi tinggi.** Produk pada cluster 2 dan kategori A perlu mendapat pemantauan stok lebih sering. Penetapan *reorder point* perlu mempertimbangkan permintaan harian dan waktu tunggu pemasok.
2. **Pantau produk dengan frekuensi penjualan menengah.** Produk cluster 4 dapat dievaluasi secara berkala, misalnya melalui pemantauan mingguan dan penyesuaian jumlah pengadaan.
3. **Evaluasi produk berkontribusi rendah.** Produk kategori E dan produk pada cluster dengan aktivitas rendah dapat dikelola melalui pemesanan terbatas, pemantauan masa simpan, dan evaluasi berkala. Penjualan rendah tidak otomatis menjadi alasan untuk menghentikan pengadaan.
4. **Perhatikan departemen dan pemasok dengan kontribusi terbesar.** Departemen MINUMAN serta pemasok dengan kontribusi QTY tinggi perlu diperhatikan dalam perencanaan pengadaan dan koordinasi pasokan.
5. **Lengkapi pencatatan transaksi.** Nomor transaksi, harga beli dan jual, margin, stok awal dan akhir, waktu tunggu pemasok, serta periode data yang lebih panjang akan meningkatkan kualitas analisis lanjutan.

## Cara Menjalankan Notebook

Notebook dijalankan menggunakan Google Colab.

1. Unduh atau *clone* repository ini.
2. Buka file `[SYNTAX] PROJECT_DATMIN_212_Mart.ipynb` melalui Google Colab.
3. Siapkan dataset penjualan dalam format Excel (`.xlsx`).
4. Jalankan setiap cell secara berurutan dari awal.
5. Ketika cell upload dataset dijalankan, unggah file Excel yang digunakan.
6. Lanjutkan eksekusi seluruh cell untuk memperoleh hasil preprocessing, statistik deskriptif, clustering, Pareto, integrasi, dan visualisasi.

**Catatan:** Nama file Excel dapat berbeda. Notebook membaca file Excel yang diunggah melalui fitur upload Google Colab.

## Struktur Repository

```text
.
├── README.md
├── [SYNTAX] PROJECT_DATMIN_212_Mart.ipynb
└── LAPORAN PROJECT DATMIN.docx
```

Jika laporan tidak ingin disertakan di repository publik, file laporan dapat dihilangkan dari struktur tersebut. Dataset mentah tidak disertakan karena tidak tersedia sebagai bagian dari berkas proyek yang dibagikan.

## Keterbatasan Analisis

- Data tidak memuat nomor transaksi, waktu transaksi, maupun identitas pelanggan. Oleh karena itu, analisis dilakukan pada tingkat produk dan tanggal, bukan analisis keranjang belanja pelanggan.
- Baris yang terindikasi duplikat dipertahankan karena belum dapat dipastikan sebagai kesalahan pencatatan.
- QTY menunjukkan jumlah unit terjual, bukan omzet, pendapatan, atau laba. Analisis belum memperhitungkan harga jual, harga pokok, maupun margin.
- Periode pengamatan hanya satu bulan sehingga belum cukup untuk menyimpulkan pola musiman atau permintaan jangka panjang.
- Rekomendasi persediaan bersifat indikatif dan perlu disesuaikan dengan stok aktual, lead time pemasok, margin, serta kondisi operasional toko.

## Tim Penyusun

**Kelompok 2 – Program Studi S-1 Statistika, Universitas Riau (2026)**

| Nama | NIM |
|---|---:|
| Ade Putra Mahardika | 2403111354 |
| Adela Mahida Putri | 2403111472 |
| Siti Rahima | 2403114778 |
| Suci Claudia Syahfitri | 2403126015 |
| Tiwi Aprista | 2403111369 |

**Dosen Pengampu:** Chairun Nas, S.Kom., M.Kom.  
**Mata Kuliah:** Data Mining  
**Fakultas:** Matematika dan Ilmu Pengetahuan Alam, Universitas Riau  
**Tahun:** 2026
