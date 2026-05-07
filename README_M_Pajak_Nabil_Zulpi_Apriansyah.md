# Analisis Sentimen Ulasan Aplikasi M-Pajak

## Identitas Mahasiswa

| Keterangan | Data |
|---|---|
| Nama | Nabil Zulpi Apriansyah |
| NIM | 14022300043 |
| Kelas | 6B |
| Program Studi | Bisnis Digital (BIS) |
| Fakultas | Fakultas Ilmu Komputer |

---

## Deskripsi Tugas

Tugas ini berisi analisis sentimen terhadap ulasan pengguna aplikasi **M-Pajak** yang tersedia di Google Play Store. Analisis dilakukan untuk mengetahui kecenderungan opini pengguna terhadap aplikasi berdasarkan komentar atau ulasan yang diberikan oleh pengguna.

Data ulasan diambil menggunakan library `google-play-scraper`, kemudian dianalisis menggunakan model **Indonesian RoBERTa dari Wilson Wongso**. Hasil analisis dikelompokkan menjadi kategori sentimen **positif**, **negatif**, dan **netral**.

---

## Aplikasi yang Dianalisis

| Keterangan | Data |
|---|---|
| Nama Aplikasi | M-Pajak |
| Developer | Direktorat Jenderal Pajak |
| Platform | Google Play Store |
| ID Aplikasi | `id.go.pajak.djp` |
| Jumlah Data Ulasan | 100 ulasan terbaru |
| Bahasa Ulasan | Bahasa Indonesia |
| Negara | Indonesia |

---

## Tujuan Analisis

Tujuan dari tugas analisis sentimen ini adalah:

1. Mengambil data ulasan pengguna dari Google Play Store.
2. Menyimpan data ulasan ke dalam file CSV.
3. Melakukan analisis sentimen terhadap komentar pengguna.
4. Mengelompokkan hasil sentimen menjadi kategori positif, negatif, dan netral.
5. Menampilkan hasil analisis dalam bentuk tabel, persentase, dan grafik.
6. Menarik kesimpulan berdasarkan hasil analisis sentimen.

---

## Tools dan Library yang Digunakan

| Tools / Library | Fungsi |
|---|---|
| Google Colab | Menjalankan kode Python secara online |
| Python | Bahasa pemrograman utama |
| google-play-scraper | Mengambil ulasan aplikasi dari Google Play Store |
| pandas | Membaca dan mengolah data CSV |
| transformers | Menjalankan model analisis sentimen |
| torch | Mendukung proses model machine learning |
| matplotlib | Membuat grafik hasil analisis |
| GitHub | Menyimpan dan mengumpulkan hasil tugas |

---

## Dataset Ulasan

Dataset yang digunakan berasal dari 100 ulasan terbaru aplikasi **M-Pajak** di Google Play Store. Data ulasan disimpan ke dalam file:

```text
ulasan_m_pajak.csv
```

Kolom data yang digunakan adalah sebagai berikut:

| Kolom | Keterangan |
|---|---|
| userName | Nama pengguna yang memberikan ulasan |
| score | Rating atau nilai bintang dari pengguna |
| at | Waktu ulasan diberikan |
| content | Isi komentar atau ulasan pengguna |

---

## Model Analisis Sentimen

Model yang digunakan dalam analisis ini adalah:

```text
w11wo/indonesian-roberta-base-prdect-id
```

Model tersebut digunakan untuk menganalisis teks ulasan berbahasa Indonesia. Hasil dari model berupa label emosi atau sentimen seperti `Happy`, `Anger`, `Fear`, dan label lainnya. Setelah itu, label tersebut dikelompokkan menjadi kategori sentimen umum.

Pengelompokan kategori sentimen yang digunakan adalah:

| Label Model | Kategori Sentimen |
|---|---|
| Happy, Love | Positif |
| Anger, Fear, Sadness, Disgust | Negatif |
| Label lainnya | Netral |

---

## Alur Pengerjaan

Tahapan pengerjaan tugas ini adalah sebagai berikut:

1. Membuka Google Colab.
2. Menginstall library `google-play-scraper`.
3. Mengambil 100 ulasan terbaru dari aplikasi **M-Pajak**.
4. Menyimpan data ulasan ke file `ulasan_m_pajak.csv`.
5. Membaca file CSV menggunakan library `pandas`.
6. Menginstall library `transformers`, `pandas`, dan `torch`.
7. Melakukan analisis sentimen menggunakan model Indonesian RoBERTa dari Wilson Wongso.
8. Mengubah label emosi menjadi kategori sentimen umum.
9. Menampilkan grafik distribusi sentimen.
10. Menghitung persentase hasil sentimen.
11. Menyimpan hasil analisis ke file `hasil_analisis_sentimen_m_pajak.csv`.
12. Membuat kesimpulan berdasarkan hasil analisis.
13. Mengupload file notebook dan dataset ke GitHub.

---

## Hasil Analisis Sentimen

Berdasarkan hasil analisis terhadap 100 ulasan terbaru aplikasi **M-Pajak**, diperoleh hasil sebagai berikut:

| Kategori Sentimen | Jumlah Ulasan | Persentase |
|---|---:|---:|
| Negatif | 88 | 88% |
| Positif | 12 | 12% |
| Netral | 0 | 0% |
| **Total** | **100** | **100%** |

Hasil tersebut menunjukkan bahwa ulasan pengguna terhadap aplikasi **M-Pajak** cenderung lebih banyak bersentimen negatif dibandingkan positif.

---

## Interpretasi Hasil

Berdasarkan hasil analisis, sebanyak **88% ulasan termasuk kategori negatif**. Hal ini menunjukkan bahwa sebagian besar pengguna memberikan tanggapan kurang baik terhadap aplikasi **M-Pajak**. Ulasan negatif dapat menunjukkan adanya kendala yang dirasakan oleh pengguna, seperti kesulitan menggunakan aplikasi, masalah akses, bug, gangguan teknis, atau fitur yang belum berjalan sesuai harapan.

Sementara itu, sebanyak **12% ulasan termasuk kategori positif**. Ulasan positif menunjukkan bahwa masih terdapat sebagian pengguna yang merasa aplikasi dapat membantu atau memberikan manfaat dalam mengakses layanan perpajakan secara digital.

Dengan demikian, hasil analisis ini dapat menjadi gambaran umum mengenai respon pengguna terhadap aplikasi **M-Pajak**. Hasil tersebut juga dapat menjadi bahan evaluasi bagi pengembang agar aplikasi dapat ditingkatkan, terutama pada aspek kestabilan, kemudahan penggunaan, dan kualitas fitur layanan.

---

## Kesimpulan

Berdasarkan hasil analisis sentimen terhadap 100 ulasan terbaru aplikasi **M-Pajak** di Google Play Store, diperoleh hasil bahwa sebanyak **88% ulasan termasuk ke dalam kategori sentimen negatif** dan **12% ulasan termasuk ke dalam kategori sentimen positif**.

Hasil tersebut menunjukkan bahwa mayoritas pengguna memberikan tanggapan negatif terhadap aplikasi **M-Pajak**. Hal ini menandakan bahwa masih banyak pengguna yang mengalami kendala atau ketidakpuasan saat menggunakan aplikasi tersebut. Kendala tersebut dapat berkaitan dengan masalah teknis, kemudahan akses, fitur yang belum optimal, atau pengalaman pengguna yang kurang sesuai harapan.

Meskipun demikian, masih terdapat 12% ulasan positif yang menunjukkan bahwa sebagian pengguna tetap merasakan manfaat dari aplikasi M-Pajak dalam mendukung akses layanan perpajakan secara digital.

Analisis sentimen ini dilakukan menggunakan model Indonesian RoBERTa dari Wilson Wongso. Dengan adanya analisis ini, komentar pengguna yang berbentuk teks dapat diolah menjadi informasi yang lebih mudah dipahami, sehingga dapat membantu mengetahui tingkat kepuasan pengguna terhadap aplikasi.

---

## Struktur File Repository

Repository ini berisi file-file berikut:

```text
UTS_ANALISIS_SENTIMEN_M_PAJAK/
│
├── README.md
├── uts_NABIL_ZULPI_APRIANSYAH_14022300043_analisis_sentimen_m_pajak.ipynb
├── ulasan_m_pajak.csv
└── hasil_analisis_sentimen_m_pajak.csv
```

Keterangan file:

| Nama File | Keterangan |
|---|---|
| `README.md` | Penjelasan lengkap mengenai tugas dan hasil analisis |
| `.ipynb` | File notebook Google Colab yang berisi kode analisis |
| `ulasan_m_pajak.csv` | Data mentah ulasan dari Google Play Store |
| `hasil_analisis_sentimen_m_pajak.csv` | Data ulasan yang sudah ditambahkan hasil sentimen |

---

## Cara Menjalankan Notebook

Untuk menjalankan notebook ini:

1. Buka file `.ipynb` menggunakan Google Colab.
2. Jalankan setiap cell kode dari atas ke bawah.
3. Pastikan semua library yang dibutuhkan sudah terinstall.
4. Jalankan proses pengambilan ulasan dari Google Play Store.
5. Jalankan proses analisis sentimen menggunakan model Wilson Wongso.
6. Lihat hasil tabel, grafik, persentase, dan kesimpulan.

---

## Penutup

Tugas ini menunjukkan bahwa ulasan pengguna dari Google Play Store dapat dianalisis menggunakan metode analisis sentimen. Dengan bantuan model machine learning, komentar pengguna dapat dikelompokkan menjadi sentimen positif dan negatif. Hasil analisis ini dapat membantu mengetahui gambaran umum kepuasan pengguna terhadap aplikasi **M-Pajak**.

---

**Dibuat oleh:**  
**Nabil Zulpi Apriansyah**  
**NIM: 14022300043**
