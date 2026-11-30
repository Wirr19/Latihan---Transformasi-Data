# Transformasi Data Event Budaya Bali

Proyek praktikum **Pertemuan 09 — Transformasi Data** (BIFP-243 Akuisisi dan Manajemen Data, Program Studi Informatika INSTIKI).

Notebook ini mengubah data tiket event budaya Bali yang sudah bersih (`event_budaya_bersih.csv`) menjadi data yang siap dianalisis: kategori diseragamkan, tanggal di-parse, teks dirapikan, fitur turunan dibuat, lalu data direshape dan di-scaling.

> Dataset berisi **data fiktif** untuk keperluan praktikum dan tidak memuat data pribadi.

**Nama / NIM:** _(isi di sini)_

---

## Isi Repositori

| Berkas | Keterangan |
|---|---|
| `Transformasi_Event_Budaya.ipynb` | Notebook utama (dijalankan di Google Colab) |
| `event_budaya_bersih.csv` | Data masukan (150 baris, 10 kolom) |
| `README.md` | Dokumen ini |

## Dataset Masukan

| Kolom | Tipe | Keterangan |
|---|---|---|
| `id_tiket` | teks | ID unik tiket |
| `tanggal_event` | teks | Tanggal event (campuran format `YYYY-MM-DD` dan `DD/MM/YYYY`) |
| `nama_event` | teks | 5 event: Festival Layang-Layang, Ubud Writers Festival, Pesta Kesenian Bali, Festival Seni Badung, Sanur Village Festival |
| `kabupaten` | teks | Denpasar, Gianyar, Badung |
| `jenis_tiket` | teks | Ejaan beragam (Reguler, VIP, Pelajar/Student) |
| `asal_pengunjung` | teks | Ejaan beragam (domestik/lokal, WNA/Turis Asing/Mancanegara) |
| `jumlah_tiket` | angka | Jumlah tiket per transaksi (1–8) |
| `harga_satuan` | angka | Harga per tiket (Rp50.000–Rp250.000) |
| `durasi_menit` | angka | Durasi acara (50–237 menit) |
| `komentar` | teks | Komentar bebas pengunjung |

## Cara Menjalankan (Google Colab)

1. Buka [colab.research.google.com](https://colab.research.google.com).
2. Pilih **File → Upload notebook**, lalu unggah `Transformasi_Event_Budaya.ipynb`.
3. Jalankan seluruh sel dengan **Runtime → Run all** (atau satu per satu dengan `Shift+Enter`).
4. Pada Langkah 2, klik **Choose Files** dan pilih `event_budaya_bersih.csv`.
5. Di akhir, `hasil_transformasi.zip` otomatis terunduh.

Pustaka yang dipakai (`pandas`, `numpy`, `matplotlib`) sudah tersedia di Colab, jadi tidak perlu instalasi tambahan.

## Alur Transformasi

| Langkah | Proses | Hasil |
|---|---|---|
| 1 | Persiapan pustaka dan struktur folder | Folder `data/`, `docs/`, `reports/` |
| 2 | Upload CSV | File tersimpan di `data/interim/` |
| 3 | Eksplorasi awal | Masalah data teridentifikasi |
| 4 | Normalisasi kategori (mapping eksplisit) | `jenis_tiket` dan `asal_pengunjung` seragam |
| 5 | Parsing tanggal dan komponen waktu | Tanggal bertipe `datetime`, 0 gagal parse |
| 6 | Normalisasi teks `komentar` | Kolom `komentar_bersih`, `komentar_token`, `jumlah_kata` |
| 7 | Fitur turunan | 8 fitur baru + grafik tren |
| 8 | Reshape wide ↔ long | Tabel wide dan long, total tiket konsisten (643) |
| 9 | Scaling min-max dan z-score | Kolom `total_bayar_minmax`, `total_bayar_z` |
| 10 | Cek k-anonymity | Evaluasi risiko re-identifikasi |
| 11 | Simpan hasil dan catatan | CSV, JSON, dan ZIP |

## Mapping Kategori

**`jenis_tiket`** (8 ejaan menjadi 3 kategori)

| Nilai mentah | Hasil |
|---|---|
| `Reguler`, `REGULER`, `reguler` | Reguler |
| `VIP`, `vip` (termasuk dengan spasi di ujung) | VIP |
| `Pelajar`, `pelajar`, `Student` | Pelajar |

**`asal_pengunjung`** (6 ejaan menjadi 2 kategori)

| Nilai mentah | Hasil |
|---|---|
| `Domestik`, `domestik`, `lokal` | Domestik |
| `Mancanegara`, `WNA`, `Turis Asing` | Mancanegara |

Spasi di awal/akhir dibuang (`str.strip()`) sebelum mapping. Nilai yang tidak ada di mapping diberi label **`Tidak Diketahui`** agar tidak hilang diam-diam dan mudah diaudit. Kolom mentah disimpan sebagai `jenis_tiket_raw` dan `asal_pengunjung_raw`.

## Penanganan Tanggal

Dua format ditemui: `YYYY-MM-DD` (101 baris) dan `DD/MM/YYYY` (49 baris). Notebook mencoba format ISO dulu, lalu `DD/MM/YYYY` untuk baris yang gagal. Format `DD/MM/YYYY` dipilih karena ada nilai seperti `24/05/2026` yang tidak mungkin berformat bulan/hari. Rentang data: 1 Maret – 26 Agustus 2026.

## Fitur Turunan

| Fitur | Teknik | Alasan |
|---|---|---|
| `total_bayar` | perkalian | Nilai transaksi sebenarnya (`jumlah_tiket × harga_satuan`) |
| `bayar_per_menit` | rasio | Membandingkan nilai ekonomi acara berdasarkan durasi |
| `segmen_durasi` | binning | Singkat (≤90), Sedang (91–180), Panjang (>180 menit) |
| `ukuran_rombongan` | binning | Kecil (1–2), Sedang (3–5), Besar (6–8 tiket) |
| `ada_keluhan` | text flag | Menandai komentar negatif sebelum emotikon/kata hilang |
| `segmen_harga` | binning | Murah, Menengah, Premium |
| `akhir_pekan` | komponen tanggal | Pola hari kerja vs akhir pekan |
| `high_season` | musim | Bulan Juli, Agustus, Desember (musim liburan Bali) |

Fitur tambahan lain: `tahun`, `bulan`, `kuartal`, `hari`, `minggu_ke`, `hari_libur`.

## Hasil Keluaran

Setelah notebook dijalankan, folder berikut terbentuk di `/content`:

```
data/
├── interim/
│   └── event_budaya_bersih.csv
└── processed/
    ├── event_transformed.csv      # data utama (31 kolom)
    ├── event_long.csv             # format long
    ├── event_wide.csv             # format wide
    └── event_transformed.parquet  # jika pyarrow tersedia
docs/
├── mapping_kategori.json          # mapping kategori (dapat dipakai ulang)
├── scaler_params.json             # parameter min, max, mean, std
└── catatan_transformasi.json      # log transformasi
reports/
└── figures/
    ├── tren_pendapatan_ma7.png
    └── perbandingan_scaling.png
```

## Wide vs Long

- **Wide** (satu baris per event, kolom per asal pengunjung): cocok untuk tabel laporan dan dashboard.
- **Long** (satu baris per kombinasi event × asal): cocok untuk analisis, `groupby`, dan grafik (seaborn/plotly).

Kedua format diverifikasi dengan `assert` bahwa total tiket sama dengan data asli (643).

## Min-Max vs Z-Score

| | Min-max | Z-score |
|---|---|---|
| Rentang | 0–1 | rata-rata 0, simpangan baku 1 |
| Peka outlier | Ya | Lebih tahan |
| Cocok untuk | KNN, jaringan saraf | Regresi, SVM, PCA |

Pada data ini `total_bayar` memiliki min 50.000, maks 2.000.000, rata-rata ≈ 545.167, dan simpangan baku ≈ 461.120. Bentuk sebaran tidak berubah; hanya skalanya.

**Catatan data leakage:** pada pemodelan, parameter scaling harus dihitung dari data latih saja, lalu dipakai untuk data uji. Karena itu parameter disimpan di `scaler_params.json`.

## Catatan Etika

Pengecekan k-anonymity pada kombinasi `tanggal_event + nama_event + asal_pengunjung + jenis_tiket` menghasilkan **k = 1**, artinya sebagian kombinasi bisa menunjuk satu transaksi. Data ini fiktif dan aman, tetapi pada data sungguhan sebaiknya dilakukan agregasi lebih kasar (bulan, kabupaten) sebelum dibagikan, sesuai UU No. 27/2022 tentang Pelindungan Data Pribadi.

## Keterbatasan

- Daftar `LIBUR` hanya berisi 4 tanggal (Nyepi, 1 Mei, 1 Juni, 17 Agustus) dan perlu dilengkapi dari kalender resmi (Galungan, Kuningan, dll.). Tanggal Nyepi sebaiknya diverifikasi.
- Daftar stopword bersifat sederhana dan sengaja tidak memuat kata *"kurang"* karena membalik makna.
- Penanda `ada_keluhan` berbasis kata kunci, bukan analisis sentimen.

## Lisensi dan Penggunaan

Dibuat untuk keperluan pembelajaran. Data bersifat fiktif.
