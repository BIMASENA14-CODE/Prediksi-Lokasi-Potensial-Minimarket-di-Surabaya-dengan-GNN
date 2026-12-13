# Prediksi Lokasi Potensial Minimarket di Surabaya dengan GNN

Proyek UAS mata kuliah Graf Sains Data (S1 Sains Data, UNESA), topik node prediction. Wilayah Kota Surabaya dibagi menjadi kotak 500 m x 500 m. Tiap kotak menjadi simpul graf, dan dua kotak bersebelahan dihubungkan bila ada jalan yang melintasi batas keduanya. Dua model GNN, GCN dan GraphSAGE, dilatih untuk menebak kotak mana yang cirinya mirip kotak yang sudah punya minimarket. Kotak berlabel 0 dengan peluang tinggi menjadi kandidat lokasi.

## Gambaran singkat

- Data: OpenStreetMap (261 toko) dan Overture Maps (486 toko). Hasil akhir memakai Overture.
- Graf: 1.069 simpul dan 1.719 busur setelah 323 kotak tanpa jalan dibuang. Bobot busur memakai log dari jumlah ruas jalan.
- Fitur: 16 fitur per kotak, antara lain sekolah, kampus, pasar, tempat ibadah, kantor, panjang jalan, jumlah bangunan, jarak ke pusat kota, restoran, bank, dan SPBU. Toko sendiri tidak dipakai sebagai fitur.
- Model: GCN dan GraphSAGE dengan susunan yang sama. Pengaturan dicari dari 24 kombinasi per model memakai data validasi, hasil akhir dari 10 pengulangan dengan pembagian data 70/15/15.
- Ukuran utama: PR-AUC, karena kotak berlabel 1 hanya sekitar 31 persen.

## Perubahan sejak proposal

| Hal | Proposal | Sekarang | Alasan |
|---|---|---|---|
| Sumber toko | OpenStreetMap saja (261 toko) | OpenStreetMap (261) dan Overture Maps (486) | Skor model pada OSM rendah |
| Kotak berlabel 1 | 187 dari 1.069 (17,5%) | OSM 187 (17,5%), Overture 331 (31,0%) | Mengikuti jumlah toko tiap sumber |
| Fitur per kotak | 8 | 16 | Skor dengan 8 fitur rendah |
| Bobot busur | Jumlah ruas jalan | log(1 + jumlah ruas jalan) | Supaya selisih bobot tidak terlalu lebar |
| Lapisan GNN | 2 untuk kedua model | Dicari 1 sampai 3 (GCN terpilih 1, GraphSAGE 2) | Tidak ada dasar tetap memilih 2 |
| Pengaturan lain | Tetap (ukuran 32, dropout 0,3) | Dicari dari 24 kombinasi per model | Supaya tidak ditentukan sembarang |
| Pengulangan | 5 pembagian data | 10 pembagian data | Skor naik-turun, rata-rata lebih stabil |

## Ringkasan metode

- **Pembagian data:** berstrata 70/15/15, yaitu 748 kotak latih, 160 validasi, dan 161 uji.
- **Jenis pembelajaran:** transductive. Seluruh graf masuk sekaligus, label kotak validasi dan uji disembunyikan saat pelatihan.
- **Pra-proses:** fitur diubah dengan log(1 + x), lalu distandarkan memakai rata-rata dan simpangan baku data latih saja.
- **Pelatihan:** loss binary cross-entropy dengan bobot kelas positif sama dengan jumlah negatif dibagi jumlah positif (sekitar 2,2 pada Overture), Adam, weight decay 5e-4, maksimal 300 epoch, berhenti bila PR-AUC validasi tidak naik selama 40 epoch.
- **Ruang pencarian pengaturan:** ukuran 32 atau 64, dropout 0,3 atau 0,5, laju belajar 0,01 atau 0,005, lapisan 1 sampai 3. Tiap kombinasi dicoba pada 5 pembagian data dan dipilih dari PR-AUC validasi saja.
- **Pengaturan terpilih:** GCN 1 lapisan, ukuran 64, dropout 0,3, laju belajar 0,01. GraphSAGE 2 lapisan, ukuran 32, dropout 0,5, laju belajar 0,01 (`outputs/pengaturan_terbaik_overture.json`).
- **Pengulangan akhir:** angka acak 0 sampai 9, pelatihan full-batch.
- Akurasi tidak dipakai sebagai ukuran karena menjawab "belum ada" untuk semua kotak sudah benar sekitar 69%.
  
## Isi repository

```text
.
├── akuisisi_data_minimarket.ipynb          ambil data OpenStreetMap, buat kotak dan busur
├── akuisisi_data(overture).ipynb           ambil data Overture Maps, buat ulang label dan fitur
├── eda_dan_pembersihan.ipynb               EDA, buang kotak tanpa jalan, tambah fitur (versi OSM)
├── eda (overture).ipynb                    EDA, pembersihan, dan fitur (versi Overture)
├── model_gcn_graphsage.ipynb               pelatihan model, versi awal
├── model_gcn_graphsage_overture_fix.ipynb  pelatihan model, pencarian pengaturan, hasil akhir
├── data/
│   ├── raw/                                data mentah (OSM, Overture, tempat kegiatan)
│   └── clean/                              kotak dan busur yang dipakai model
├── outputs/                                tabel hasil, grafik, dan peta
└── requirements.txt
```

## Urutan menjalankan

Jalankan dari folder utama repository, karena semua notebook membaca `data/` dan menulis ke `outputs/` dengan alamat relatif.

1. `akuisisi_data_minimarket`, `eda_dan_pembersihan`, lalu `model_gcn_graphsage` adalah jalur OpenStreetMap.
2. `akuisisi_data(overture)`, `eda (overture)`, lalu `model_gcn_graphsage_overture_fix` adalah jalur Overture dan dipakai untuk hasil akhir. Notebook akuisisi Overture butuh paket `overturemaps` dan koneksi internet.

Kedua jalur menulis ke nama berkas yang sama di `data/clean/`, jadi jalur yang dijalankan terakhir menimpa yang sebelumnya. Isi `data/clean/` saat ini adalah versi Overture.

## Hasil (Overture, rata-rata 10 pengulangan di data uji)

Tebakan acak untuk PR-AUC adalah 0,310. Angka dalam kurung adalah simpangan baku.

| Model | PR-AUC | ROC-AUC | F1 | Precision | Recall |
|---|---|---|---|---|---|
| GCN | 0,619 (0,073) | 0,799 (0,036) | 0,621 (0,054) | 0,528 (0,063) | 0,782 (0,135) |
| GraphSAGE | 0,632 (0,050) | 0,808 (0,029) | 0,615 (0,042) | 0,523 (0,048) | 0,758 (0,098) |

Pada OpenStreetMap hasilnya lebih rendah (PR-AUC sekitar 0,44 untuk kedua model, tebakan acak 0,175), dan itu alasan kami menambah sumber Overture. Selisih GCN dan GraphSAGE jauh di bawah simpangan baku, jadi kami tidak menyimpulkan salah satunya lebih baik. Uji dengan busur dibuang atau diacak juga memberi skor yang hampir sama, sehingga manfaat graf belum terbukti pada data ini.

### Perbandingan OpenStreetMap dan Overture

Tebakan acak PR-AUC sama dengan proporsi kotak berlabel 1, jadi berbeda antar sumber. Kolom terakhir adalah PR-AUC setelah dikoreksi tebakan acak, yaitu (PR-AUC − acak) / (1 − acak).

| Sumber | Kotak berlabel 1 | Tebakan acak | PR-AUC GCN | PR-AUC GraphSAGE | Terkoreksi (GCN / GraphSAGE) |
|---|---|---|---|---|---|
| OpenStreetMap | 187 (17,5%) | 0,175 | 0,442 | 0,440 | sekitar 0,32 / 0,32 |
| Overture | 331 (31,0%) | 0,310 | 0,619 | 0,632 | sekitar 0,45 / 0,47 |

Label kedua sumber tidak persis sebanding karena toko dikenali dari sumber yang berbeda.

### Apakah graf berperan?

PR-AUC pada data Overture dengan tiga versi busur (rata-rata 5 pengulangan):

| Model | Busur asli | Tanpa busur | Busur diacak |
|---|---|---|---|
| GCN | 0,606 | 0,614 | 0,611 |
| GraphSAGE | 0,617 | 0,592 | 0,621 |

Selisihnya jauh di bawah simpangan baku (sekitar 0,03 sampai 0,09). Dugaan kami, yang belum diuji, graf terlalu jarang (rata-rata 3,2 tetangga) dan label antartetangga hanya agak mirip (assortativity 0,13 pada Overture, 0,18 pada OSM).

### Pembagian per blok wilayah

Kota dibagi menjadi 47 blok (6 × 6 kotak), dan satu blok utuh masuk ke latih, validasi, atau uji, untuk mengurangi risiko data uji "mengintip" lewat tetangga yang mirip. Hasil ada di `outputs/hasil_pembagian_blok_overture.csv` (10 pengulangan).

| Model | Busur asli | Tanpa busur |
|---|---|---|
| GCN | 0,584 | 0,583 |
| GraphSAGE | 0,564 | 0,587 |

Skor turun dibanding pembagian acak, tetapi masih sekitar dua kali tebakan acak pada pembagian ini (0,294).

### Jumlah lapisan

GCN yang dipaksa 2 lapisan mendapat PR-AUC 0,599 (0,098), lebih rendah dari GCN 1 lapisan terpilih (0,619). Lima kombinasi teratas pada pencarian pengaturan skornya berdekatan, jadi pilihan jumlah lapisan tidak tegas. Lihat `outputs/hasil_dua_lapisan_overture.csv` dan `outputs/hasil_pencarian_pengaturan_overture.csv`.

## Kandidat lokasi

Daftar 20 kandidat teratas (kotak berlabel 0 dengan peluang tertinggi) ada di `outputs/kandidat_lokasi_potensial_overture.csv`. Lima teratas:

| Peringkat | id_kotak | Peluang |
|---|---|---|
| 1 | 1044 | 0,866 |
| 2 | 954 | 0,857 |
| 3 | 578 | 0,816 |
| 4 | 572 | 0,813 |
| 5 | 671 | 0,812 |

Petanya ada di `outputs/peta_lokasi_potensial_overture.png`.

### Pemeriksaan manual lewat Google Maps

Berkas `outputs/cek_manual_google_maps_overture.csv` berisi 55 kotak untuk diperiksa manual: 20 kandidat teratas dan kotak berlabel 0 acak sebagai pembanding, masing-masing dengan tautan Google Maps ke titik tengah kotak. Tujuannya melihat apakah kandidat lebih sering sudah punya minimarket yang belum tercatat dibanding kotak label 0 acak. Kolom `hasil_manual` saat ini belum diisi, jadi kandidat belum diperiksa di lapangan.

## Catatan

- Label berasal dari data terbuka, jadi kotak berlabel 0 bisa saja sudah punya toko yang belum tercatat.
- Peluang tinggi berarti ciri kawasannya mirip kotak yang sudah punya minimarket. Itu bukan jaminan lokasinya menguntungkan. Model tidak memakai omzet, sewa, atau pesaing.
- Berkas di `outputs/` tanpa akhiran `_overture` dihasilkan `model_gcn_graphsage.ipynb` dan memakai isi `data/clean/` saat notebook itu dijalankan. Hasil yang dilaporkan ada di berkas berakhiran `_overture`.
- Berkas `data/raw/overture_place.geojson` cukup besar (sekitar 77 MB). Rilis Overture yang dipakai tercatat di `overture_place.geojson.state`.
- Label dan fitur komersial (restoran, bank, SPBU) pada versi Overture berasal dari sumber yang sama, dan toko dikenali dari teks nama. Pengaruhnya belum diuji.
- Data uji hanya sekitar 161 kotak per pembagian, sehingga simpangan baku antarpengulangan besar (0,05 sampai 0,07). Hasil juga baru dari satu kota dan satu ukuran kotak (500 m).
- Kotak di pantai dan batas kota punya lebih sedikit tetangga, sehingga informasinya lebih sedikit.

## Akuisisi data Overture Maps

- **Tema dan tipe:** `places` / `place`, diambil dengan paket `overturemaps` untuk kotak pembatas Surabaya (bujur 112,5916 sampai 112,8467, lintang −7,3514 sampai −7,1842).
- **Rilis:** `2026-11-18.0`.
- **Tanggal pengambilan:** 11 Desember 2026.
- **Hasil:** 486 toko ritel modern dikenali dari teks nama, dibanding 261 pada OpenStreetMap.
  
## Anggota kelompok

- Bima Sena (24031554214), ketua
- Fawazul Ammar (24031554136)
- Satya Apta Mahardika (24031554024)
- Wahyu Prasetyono (24031554133)
