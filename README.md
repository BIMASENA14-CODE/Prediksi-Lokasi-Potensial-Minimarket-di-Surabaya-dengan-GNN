# Prediksi Lokasi Potensial Minimarket di Surabaya dengan Graph Neural Network (GNN)

Proyek ini bertujuan memodelkan dan memprediksi lokasi potensial pembangunan minimarket di Kota Surabaya menggunakan pendekatan berbasis graf (*Graph Neural Network* / GNN). Wilayah Surabaya dibagi ke dalam unit grid berukuran $500\text{ m} \times 500\text{ m}$ yang direpresentasikan sebagai simpul (*node*), dengan keterhubungan spasial antar-grid sebagai sisi (*edge*) untuk menangkap pengaruh lingkungan dan sebaran fasilitas di sekitarnya.

---

## Struktur Direktori Proyek

```text
Prediksi-Lokasi-Potensial-Minimarket-di-Surabaya-dengan-GNN/
├── 01_akuisisi_data_minimarket.ipynb   # Notebook akuisisi data OSM, pembuatan grid 500m, dan pelabelan
├── data/
│   ├── raw/                            # Data mentah hasil ekstraksi OpenStreetMap (OSM)
│   │   ├── minimarket_osm.csv          # Titik lokasi eksisting minimarket di Surabaya
│   │   └── tempat_kegiatan_osm.csv     # Titik Point of Interest (POI) / tempat aktivitas masyarakat
│   └── clean/                          # Data hasil pembersihan dan pembentukan struktur graf
│       ├── kotak_500m.csv              # Seluruh grid 500m x 500m wilayah studi
│       ├── kotak_500m_bersih.csv       # Dataset simpul (node) grid yang telah dibersihkan
│       ├── busur_kotak_500m.csv        # Daftar ketetanggaan (edge) antar-grid 500m
│       └── busur_kotak_500m_bersih.csv # Dataset sisi (edge) graf yang siap digunakan untuk pemodelan
├── outputs/                            # Hasil visualisasi peta dan eksplorasi spasial
│   ├── 01_peta_minimarket_surabaya.png # Peta persebaran titik minimarket di Kota Surabaya
│   └── 01_peta_kotak_label.png         # Peta grid 500m beserta status label keberadaan minimarket
├── .gitignore                          # Daftar file/folder yang diabaikan Git
└── README.md                           # Dokumentasi utama proyek
```

---

## Tahapan Alur Kerja (*Pipeline*)

1. **Akuisisi Data Spasial (`01_akuisisi_data_minimarket.ipynb`)**
   * Mengambil data titik lokasi minimarket (`minimarket_osm.csv`) dan titik pusat kegiatan/POI (`tempat_kegiatan_osm.csv`) di Kota Surabaya dari OpenStreetMap (OSM).
2. **Pembentukan Grid & Struktur Graf (`data/clean/`)**
   * Membagi wilayah Kota Surabaya menjadi sel grid berukuran $500\text{ m} \times 500\text{ m}$ (`kotak_500m_bersih.csv`).
   * Membangun relasi ketetanggaan antar-grid (`busur_kotak_500m_bersih.csv`) sebagai representasi graf spasial.
   * Menghasilkan visualisasi persebaran minimarket dan label grid pada folder `outputs/`.
3. **Pemodelan & Prediksi dengan GNN *(Tahap Lanjutan)***
   * Ekstraksi fitur tiap simpul grid berdasarkan kepadatan POI dan karakteristik lingkungan.
   * Pelatihan model GNN untuk memprediksi probabilitas potensi lokasi minimarket pada grid yang belum memiliki minimarket.

---

## Cara Menjalankan Proyek

1. **Clone repositori ini:**
   ```bash
   git clone https://github.com/BIMASENA14-CODE/Prediksi-Lokasi-Potensial-Minimarket-di-Surabaya-dengan-GNN.git
   cd Prediksi-Lokasi-Potensial-Minimarket-di-Surabaya-dengan-GNN
   ```
2. **Pastikan library Python pendukung sudah terpasang** (seperti `pandas`, `geopandas`, `osmnx`, `shapely`, `matplotlib`, `networkx`, serta framework GNN seperti `torch` / `torch-geometric`).
3. **Jalankan notebook secara berurutan**, dimulai dari `01_akuisisi_data_minimarket.ipynb`.

---

## Tim Pengembang

* **Bima Sena**
* **Fawazul Ammar**
* **Satya**
* **Wahyu Prasetyono**