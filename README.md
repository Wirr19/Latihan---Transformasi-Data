# Tugas Modul 09 — Transformasi Data Event Budaya Bali

Tugas praktikum **Pertemuan 09 — Transformasi Data** (Akuisisi dan Manajemen Data, Program Studi Informatika INSTIKI).

Notebook mengubah data tiket event budaya Bali (`event_budaya_bersih.csv`) menjadi data siap analisis: kategori diseragamkan, tanggal di-parse, teks dirapikan, fitur turunan dibuat, data direshape (wide/long), dan di-scaling.

> Dataset berisi **data fiktif** dan tidak memuat data pribadi. Notebook **tidak menyimpan API key**.

**Nama / NIM:** _(isi di sini)_

---

## Pemenuhan Tugas dan Rubrik

| Tugas | Aspek rubrik (bobot) | Pemenuhan | Lokasi di notebook |
|---|---|---|---|
| Transformasi pada dataset sendiri, minimal 6 derived feature beserta alasan | Kualitas dan relevansi derived feature (30%) | 8 derived feature utama, setiap fitur punya teknik dan alasan (tabel `alasan_fitur`) | Langkah 5, 6, 7 |
| Mapping eksplisit minimal 2 kolom, simpan JSON, jelaskan nilai tak dikenal | Normalisasi kategori dan dokumentasi mapping (25%) | 2 kolom (`jenis_tiket`, `asal_pengunjung`), disimpan ke `docs/mapping_kategori.json`, nilai tak dikenal menjadi `Tidak Diketahui` dan diuji dengan contoh | Langkah 4 |
| Format wide dan long beserta skenario | Kebenaran reshape dan scaling (25%) | Tabel wide dan long, `assert` total tiket sama (643), skenario penggunaan dijelaskan dan didemokan | Langkah 8 |
| Bandingkan min-max dan z-score pada satu kolom, jelaskan kapan sesuai | Kebenaran reshape dan scaling (25%) | Kolom `total_bayar`: statistik, histogram, uji sensitivitas outlier, penjelasan kapan masing-masing dipakai | Langkah 9 |
| Notebook rapi dan ada catatan transformasi | Kerapian notebook dan catatan (20%) | Langkah bernomor, ringkasan sebelum/sesudah, `catatan_transformasi.json`, tabel keputusan dan keterbatasan | Langkah 10, 11, Catatan Transformasi |

**Ketentuan pengumpulan:** notebook sudah berisi output di setiap sel (tanpa output dianggap belum dikerjakan), tanpa API key, dan dikumpulkan tepat waktu (terlambat dikenai pengurangan 10% per hari kerja).

## Isi Repositori

| Berkas | Keterangan |
|---|---|
| `Transformasi_Event_Budaya.ipynb` | Notebook utama, lengkap dengan output |
| `event_budaya_bersih.csv` | Data masukan (150 baris, 10 kolom) |
| `README.md` | Dokumen ini |

## Dataset Masukan

| Kolom | Keterangan |
|---|---|
| `id_tiket` | ID unik tiket |
| `tanggal_event` | Tanggal event, campuran format `YYYY-MM-DD` dan `DD/MM/YYYY` |
| `nama_event` | 5 event: Festival Layang-Layang, Ubud Writers Festival, Pesta Kesenian Bali, Festival Seni Badung, Sanur Village Festival |
| `kabupaten` | Denpasar, Gianyar, Badung |
| `jenis_tiket` | Ejaan beragam (Reguler, VIP, Pelajar/Student) |
| `asal_pengunjung` | Ejaan beragam (domestik/lokal, WNA/Turis Asing/Mancanegara) |
| `jumlah_tiket` | Jumlah tiket per transaksi (1–8) |
| `harga_satuan` | Harga per tiket (Rp50.000–Rp250.000) |
| `durasi_menit` | Durasi acara (menit) |
| `komentar` | Komentar bebas pengunjung |

## Cara Menjalankan (Google Colab)

1. Buka [colab.research.google.com](https://colab.research.google.com).
2. **File → Upload notebook**, pilih `Transformasi_Event_Budaya.ipynb`.
3. Jalankan ulang dengan **Runtime → Run all** (opsional, output sudah tersimpan).
4. Pada Langkah 2, klik **Choose Files** dan pilih `event_budaya_bersih.csv`.
5. Di akhir, `hasil_transformasi.zip` (data, dokumentasi, grafik) otomatis terunduh.

Pustaka yang dipakai (`pandas`, `numpy`, `matplotlib`) sudah tersedia di Colab. Output yang tersimpan dihasilkan dengan pandas 3.x, sehingga beberapa tampilan kecil (mis. tipe `str` vs `object`) bisa sedikit berbeda jika dijalankan ulang di versi lain.

## Alur Transformasi

| Langkah | Proses | Hasil |
|---|---|---|
| 1 | Persiapan pustaka dan folder | `data/`, `docs/`, `reports/` |
| 2 | Upload CSV | File di `data/interim/` |
| 3 | Eksplorasi awal | 8 ejaan `jenis_tiket`, 6 ejaan `asal_pengunjung`, 49 tanggal format lain |
| 4 | Normalisasi kategori | `jenis_tiket` menjadi 3 kategori, `asal_pengunjung` menjadi 2 |
| 5 | Parsing tanggal dan komponen waktu | 0 tanggal gagal parse (1 Mar–26 Agu 2026) |
| 6 | Normalisasi teks komentar | `komentar_bersih`, `komentar_token`, `jumlah_kata` |
| 7 | Fitur turunan | 8 fitur utama + grafik tren 7 hari |
| 8 | Reshape wide ↔ long | Total 643 tiket konsisten |
| 9 | Scaling min-max dan z-score | `total_bayar_minmax`, `total_bayar_z` |
| 10 | Cek k-anonymity | k = 1 |
| 11 | Simpan hasil dan catatan | Dataset akhir 150 baris × 31 kolom |

## Mapping Kategori

**`jenis_tiket`**

| Nilai mentah | Hasil |
|---|---|
| `Reguler`, `REGULER`, `reguler` | Reguler |
| `VIP`, `vip` (dengan spasi di ujung) | VIP |
| `Pelajar`, `pelajar`, `Student` | Pelajar |

**`asal_pengunjung`**

| Nilai mentah | Hasil |
|---|---|
| `Domestik`, `domestik` (dengan spasi), `lokal` | Domestik |
| `Mancanegara`, `WNA`, `Turis Asing` | Mancanegara |

**Penanganan nilai tak dikenal.** Spasi ujung dibuang (`str.strip()`), lalu nilai dipetakan. Nilai yang tidak ada di mapping diberi label `Tidak Diketahui`, tidak dibuang dan tidak ditebak. Dengan begitu jumlah baris tetap, mudah diaudit, dan mapping tinggal ditambah saat kategori baru muncul. Pada data ini jumlah `Tidak Diketahui` adalah 0; notebook juga menguji perilakunya dengan contoh `Diplomat` dan `student` (huruf kecil). Kolom mentah disimpan sebagai `jenis_tiket_raw` dan `asal_pengunjung_raw`.

## Penanganan Tanggal

Dua format: `YYYY-MM-DD` (101 baris) dan `DD/MM/YYYY` (49 baris). Format ISO dicoba dulu, sisanya diparse sebagai `DD/MM/YYYY`. Format hari/bulan dipilih karena ada nilai seperti `24/05/2026` yang tidak mungkin berformat bulan/hari.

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
| `high_season` | musim | Juli, Agustus, Desember (musim liburan Bali) |

Fitur pendukung lain: `tahun`, `bulan`, `kuartal`, `hari`, `minggu_ke`, `hari_libur`, `jumlah_kata`.

## Wide vs Long

| | Wide | Long |
|---|---|---|
| Bentuk | Satu baris per event, kolom `Domestik` dan `Mancanegara` | Satu baris per kombinasi event × asal |
| Skenario | Laporan ke penyelenggara, dashboard, membandingkan dua kolom (mis. persen mancanegara) | `groupby`, grafik dengan `hue`, pemodelan, kategori baru tanpa menambah kolom |
| Contoh pada data | Persentase mancanegara per event, 46,1% (Ubud Writers Festival) sampai 63,4% (Sanur Village Festival) | Total tiket per asal: Domestik 285, Mancanegara 358 |

Kedua bentuk diverifikasi dengan `assert` bahwa total tiket sama dengan data asli (643).

## Min-Max vs Z-Score (kolom `total_bayar`)

Parameter: min 50.000, maks 2.000.000, rata-rata ≈ 545.167, simpangan baku ≈ 461.120. Sebaran condong ke kanan (skewness 1,51), dan 11 dari 150 transaksi memiliki |z| > 2.

| | Min-max | Z-score |
|---|---|---|
| Hasil | Rentang tetap 0–1 | Rata-rata 0, simpangan baku 1 |
| Sesuai untuk | KNN, jaringan saraf, data tanpa outlier ekstrem | Regresi, SVM, PCA, mendeteksi nilai tak biasa (|z| > 2) |
| Kelemahan | Ditentukan hanya oleh min dan maks, satu outlier menekan nilai lain | Rentang tidak terbatas, mean dan simpangan baku tetap bisa tergeser outlier |

Uji sensitivitas (menambah satu transaksi Rp10.000.000): nilai median berubah dari 0,173 menjadi 0,034 pada min-max, sedangkan pada z-score dari −0,342 menjadi −0,246. Jadi min-max jauh lebih terpengaruh oleh outlier.

**Data leakage:** pada pemodelan, parameter scaling dihitung dari data latih saja, lalu dipakai untuk data uji. Karena itu parameter disimpan di `scaler_params.json`.

## Hasil Keluaran

```
data/
├── interim/event_budaya_bersih.csv
└── processed/
    ├── event_transformed.csv      # data utama (150 baris × 31 kolom)
    ├── event_long.csv
    └── event_wide.csv
docs/
├── mapping_kategori.json
├── scaler_params.json
└── catatan_transformasi.json
reports/figures/
├── tren_pendapatan_ma7.png
└── perbandingan_scaling.png
```

`hasil_transformasi.zip` memuat seluruh folder `data/processed`, `docs`, dan `reports/figures`.

## Catatan Etika

Pengecekan k-anonymity pada kombinasi `tanggal_event + nama_event + asal_pengunjung + jenis_tiket` menghasilkan **k = 1**, artinya ada kombinasi yang menunjuk satu transaksi. Data ini fiktif sehingga aman, tetapi pada data sungguhan perlu agregasi lebih kasar (bulan, kabupaten) sebelum dibagikan, sesuai UU No. 27/2022 tentang Pelindungan Data Pribadi.

## Keterbatasan

- Daftar `LIBUR` baru berisi 4 tanggal (Nyepi, 1 Mei, 1 Juni, 17 Agustus) dan perlu dilengkapi dari kalender resmi (Galungan, Kuningan, dll.). Tanggal Nyepi sebaiknya diverifikasi.
- Daftar stopword sederhana; kata *kurang* sengaja dipertahankan karena membalik makna.
- `ada_keluhan` berbasis kata kunci, bukan analisis sentimen.
