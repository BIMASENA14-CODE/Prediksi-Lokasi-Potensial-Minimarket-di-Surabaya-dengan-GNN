# Prediksi Lokasi Potensial Minimarket di Surabaya dengan GNN

Proyek UAS mata kuliah Graf Sains Data (S1 Sains Data, UNESA), topik node prediction. Wilayah Kota Surabaya dibagi menjadi kotak 500 m x 500 m. Tiap kotak menjadi simpul graf, dan dua kotak bersebelahan dihubungkan bila ada jalan yang melintasi batas keduanya. Dua model GNN, GCN dan GraphSAGE, dilatih untuk menebak kotak mana yang cirinya mirip kotak yang sudah punya minimarket. Kotak berlabel 0 dengan peluang tinggi menjadi kandidat lokasi.

## Gambaran singkat

- Data: OpenStreetMap (261 toko) dan Overture Maps (486 toko). Hasil akhir memakai Overture.
- Graf: 1.069 simpul dan 1.719 busur setelah 323 kotak tanpa jalan dibuang. Bobot busur memakai log dari jumlah ruas jalan.
- Fitur: 16 fitur per kotak, antara lain sekolah, kampus, pasar, tempat ibadah, kantor, panjang jalan, jumlah bangunan, jarak ke pusat kota, restoran, bank, dan SPBU. Toko sendiri tidak dipakai sebagai fitur.
- Model: GCN dan GraphSAGE dengan susunan yang sama. Pengaturan dicari dari 24 kombinasi per model memakai data validasi, hasil akhir dari 10 pengulangan dengan pembagian data 70/15/15.
- Ukuran utama: PR-AUC, karena kotak berlabel 1 hanya sekitar 31 persen.

## Isi repository

```text
.
├── 01_akuisisi_data_osm.ipynb              ambil data OpenStreetMap, buat kotak dan busur
├── 02_akuisisi_data_overture.ipynb         ambil data Overture Maps, buat ulang label dan fitur
├── 03_eda_dan_pembersihan_osm.ipynb        EDA, buang kotak tanpa jalan, tambah fitur (versi OSM)
├── 04_eda_dan_pembersihan_overture.ipynb   EDA, pembersihan, dan fitur (versi Overture)
├── 05_model_gcn_graphsage_osm.ipynb        pelatihan model, versi awal
├── 06_model_gcn_graphsage_overture.ipynb   pelatihan model, pencarian pengaturan, hasil akhir
├── data/
│   ├── raw/                                data mentah (OSM, Overture, tempat kegiatan)
│   └── clean/                              kotak dan busur yang dipakai model
├── outputs/                                tabel hasil, grafik, dan peta
├── docs/                                   presentasi akhir dan peta yang bisa di-zoom
└── requirements.txt
```

## Urutan menjalankan

Jalankan dari folder utama repository, karena semua notebook membaca `data/` dan menulis ke `outputs/` dengan alamat relatif.

1. Notebook 01 dan 03, lalu 05, adalah jalur OpenStreetMap.
2. Notebook 02, 04, dan 06 adalah jalur Overture dan dipakai untuk hasil akhir. Notebook 02 butuh paket `overturemaps` dan koneksi internet.

Kedua jalur menulis ke nama berkas yang sama di `data/clean/`, jadi jalur yang dijalankan terakhir menimpa yang sebelumnya. Isi `data/clean/` saat ini adalah versi Overture.

## Hasil (Overture, rata-rata 10 pengulangan di data uji)

Tebakan acak untuk PR-AUC adalah 0,310. Angka dalam kurung adalah simpangan baku.

| Model | PR-AUC | ROC-AUC | F1 | Precision | Recall |
|---|---|---|---|---|---|
| GCN | 0,619 (0,073) | 0,799 (0,036) | 0,621 (0,054) | 0,528 (0,063) | 0,782 (0,135) |
| GraphSAGE | 0,632 (0,050) | 0,808 (0,029) | 0,615 (0,042) | 0,523 (0,048) | 0,758 (0,098) |

Pada OpenStreetMap hasilnya lebih rendah (PR-AUC sekitar 0,44 untuk kedua model, tebakan acak 0,175), dan itu alasan kami menambah sumber Overture. Selisih GCN dan GraphSAGE jauh di bawah simpangan baku, jadi kami tidak menyimpulkan salah satunya lebih baik. Uji dengan busur dibuang atau diacak juga memberi skor yang hampir sama, sehingga manfaat graf belum terbukti pada data ini.

## Kandidat lokasi

Daftar 20 kandidat teratas (kotak berlabel 0 dengan peluang tertinggi) ada di `outputs/kandidat_lokasi_potensial_overture.csv`. Lima teratas:

| Peringkat | id_kotak | Peluang |
|---|---|---|
| 1 | 1044 | 0,866 |
| 2 | 954 | 0,857 |
| 3 | 578 | 0,816 |
| 4 | 572 | 0,813 |
| 5 | 671 | 0,812 |

Petanya ada di `outputs/peta_lokasi_potensial_overture.png`. Untuk melihat kandidat di peta wilayah dengan batas kecamatan, buka `docs/Peta_Zoom_Kandidat_Minimarket_Surabaya.html` di peramban lalu geser dan zoom dengan mouse.

## Catatan

- Label berasal dari data terbuka, jadi kotak berlabel 0 bisa saja sudah punya toko yang belum tercatat.
- Peluang tinggi berarti ciri kawasannya mirip kotak yang sudah punya minimarket. Itu bukan jaminan lokasinya menguntungkan. Model tidak memakai omzet, sewa, atau pesaing.
- Berkas di `outputs/` tanpa akhiran `_overture` dihasilkan notebook 05 dan memakai isi `data/clean/` saat notebook itu dijalankan. Hasil yang dilaporkan ada di berkas berakhiran `_overture`.
- Berkas `data/raw/overture_place.geojson` cukup besar (sekitar 77 MB). Rilis Overture yang dipakai tercatat di `overture_place.geojson.state`.

## Anggota kelompok

- Bima Sena (24031554214), ketua
- Fawazul Ammar (24031554136)
- Satya Apta Mahardika (24031554024)
- Wahyu Prasetyono (24031554133)
