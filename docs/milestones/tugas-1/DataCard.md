# Data Card: Tokopedia Product Reviews 2025

## Profil Dataset Utama
- **Sumber Data**: Kaggle Dataset (Tokopedia Product Reviews 2025)
- **Penerbit Data**: Salman Abdurrahman
- **Rentang Waktu Data**: 18 November 2015 – 12 Desember 2025 (10 Tahun Data Historis)
- **Jumlah Rekor Data**: 65.543 entri baris ulasan pelanggan
- **URL/DOI**: https://www.kaggle.com/datasets/salmanabdu/tokopedia-product-reviews-2025
- **Lisensi**: Educational & Research Purpose
- **Versi**: 1.0 (Initial Kaggle Release)
- **Tanggal Akses**: 01 Maret 2026
- **Atribut Utama**: `review_text`, `rating`, `product_category`, `review_date`, dan `sold_count`
- **Target Variable**: `sentiment_label` (positif, netral, negatif)

---

## Struktur Atribut Data

| Nama Atribut | Tipe Data | Deskripsi |
| :--- | :--- | :--- |
| `review_text` | String/Teks | Teks ulasan kualitatif yang diberikan oleh pembeli produk. |
| `rating` | Integer (1-5) | Skor rating numerik yang dipilih pengguna. |
| `product_category` | Categorical | Kategori industri produk (Makanan & Minuman, Olahraga, Pertukangan, dll). |
| `review_date` | Datetime | Stempel waktu saat ulasan dikirimkan oleh pembeli. |
| `sold_count` | Integer | Total unit produk yang berhasil terjual pada toko. |
| `sentiment_label` | Categorical | Label klasifikasi sentimen hasil ekstraksi: positif, netral, dan negatif. |

---

## Justifikasi Pemilihan Dataset & Potensi Bias Data
Dataset ini dipilih karena mencakup rentang waktu 10 tahun yang sangat representatif terhadap perkembangan ekosistem e-commerce Indonesia. Namun, hasil data profiling menunjukkan adanya isu ketidakseimbangan kelas (Imbalanced Dataset) yang sangat ekstrem. Sebanyak 97,5% ulasan berlabel positif, sedangkan ulasan negatif dan netral hanya mencakup sekitar 2,5% dari total populasi data.

Fenomena ini dipicu oleh Positive Bias, yaitu kecenderungan perilaku konsumen Indonesia yang memberikan rating bintang 5 secara otomatis jika barang sampai tepat waktu, meskipun ada sedikit kekurangan. Walaupun berjumlah minoritas, ulasan negatif dan netral membawa dampak ekonomi paling merusak bagi penjual, sehingga memerlukan penanganan teknik khusus seperti resampling (SMOTE) atau penyesuaian bobot kelas (Class Weight).

---

## Isu Sensitivitas Data & Tata Kelola Izin
- **Perlindungan Data Pribadi (PII)**: Seluruh data telah dianonimkan. Atribut identifikasi personal seperti nama akun pembeli, nomor telepon, dan alamat rumah telah dihapus dari berkas publik.
- **Lisensi & Hak Cipta**: Dataset ini berada di bawah lisensi Educational & Research Purpose. Tim proyek memiliki izin penuh untuk mengunduh, mengolah, dan mempublikasikan hasil analisis dataset ini khusus untuk kepentingan pembelajaran akademis dan penelitian ilmiah tanpa melanggar ketentuan hukum maupun batasan lisensi pemilik data.