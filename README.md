# Get Weather Info with Multi-Threading

> **Project 1 - Komputasi Paralel**  
> Mengambil data cuaca kecamatan di Jawa Tengah menggunakan multi-threading untuk meningkatkan performa

## 👥 Kelompok

- Phasya Vigo Khalil Nugroho - 235150300111004
- Muhammad Rafie Habibi Fauzi - 235150307111011
- Daffa Fawwaz Garibaldi - 235150301111009

## 📋 Deskripsi

Program ini mengambil data cuaca real-time dari [WeatherAPI.com](https://www.weatherapi.com/) untuk semua kecamatan di Jawa Tengah menggunakan **multi-threading** untuk mempercepat proses pengambilan data secara parallel.

### Fitur Utama

✅ Multi-threading untuk request parallel (hingga 20 concurrent threads)  
✅ Automatic retry dengan exponential backoff  
✅ Filter validasi untuk memastikan lokasi di Central Java  
✅ Output ke Excel dengan data terstruktur  
✅ Error handling yang robust

## 📁 Struktur Project

```
Get weather info with Multi Threading/
├── README.md                          # Dokumentasi utama (file ini)
├── requirements.txt                   # Python dependencies
├── .gitignore                         # Git ignore rules
│
├── src/                               # Source code
│   └── weatherMultiThread.py          # Script utama dengan threading
│
├── data/                              # Data files
│   ├── input/                         # Input data
│   │   └── kecamatan_jawa_tengah_clean_full.xlsx
│   │
│   └── output/                        # Output results
│       └── kecamatan_jawa_tengah_REKAP_threading.xlsx
│
├── scripts/                           # Utility scripts
│   ├── scraping/                      # Web scraping scripts
│   │   └── cobawebskrep.py           # Scrape kecamatan dari Wikipedia
│   │
│   └── conversion/                    # Data conversion utilities
│       └── cobajsontocsv.py          # Convert JSON to CSV
│
├── docs/                              # Documentation
│   ├── USAGE.md                       # Panduan penggunaan lengkap
│   └── API_INFO.md                    # Info WeatherAPI & konfigurasi
│
└── archive/                           # Archived files
    ├── kecamatan_jawa_tengah.json
    ├── kecamatan_jawa_tengah.csv
    └── kecamatan_jawa_tengah_REKAP_asyncio.xlsx
```

## 🚀 Quick Start

### Instalasi

1. Clone atau download repository ini
2. Install dependencies:

```bash
pip install -r requirements.txt
```

3. Dapatkan API key gratis dari [weatherapi.com](https://www.weatherapi.com/)
4. Masukkan API key Anda ke `src/weatherMultiThread.py`:

```python
API_KEY = "your_api_key_here"
```

### Menjalankan Program

```bash
cd src
python weatherMultiThread.py
```

**Input:** `data/input/kecamatan_jawa_tengah_clean_full.xlsx`  
**Output:** `data/output/kecamatan_jawa_tengah_REKAP_threading.xlsx`

## 📊 Cara Kerja

1. **Load Data Input**: Program membaca file Excel dengan daftar kecamatan
2. **Filter & Clean**: Nama kecamatan dibersihkan dan dideduplikasi
3. **Parallel Processing**: Setiap kecamatan diproses dalam thread terpisah
4. **API Request**: Request data cuaca ke WeatherAPI.com
5. **Validation**: Filter lokasi yang benar-benar di Central Java
6. **Save Results**: Simpan hasil valid ke Excel

### Contoh Output

| Kecamatan | Last Update | Temperature (°C) | Humidity (%) | Condition | Wind Speed (km/h) | Wind Direction | UV Index |
|-----------|-------------|------------------|--------------|-----------|-------------------|----------------|----------|
| Semarang Tengah | 2024-09-19 14:30 | 31.2 | 65 | Partly cloudy | 15.1 | SE | 6 |
| Solo | 2024-09-19 14:30 | 32.5 | 60 | Sunny | 12.3 | E | 7 |

## 📚 Dokumentasi Lengkap

- **[USAGE.md](docs/USAGE.md)** - Panduan penggunaan lengkap semua script
- **[API_INFO.md](docs/API_INFO.md)** - Informasi WeatherAPI & konfigurasi

## 🛠️ Requirements

- Python 3.7+
- requests
- pandas
- openpyxl
- beautifulsoup4 (untuk scraping script)

## 📝 Catatan

- API gratis WeatherAPI memiliki limit 1,000,000 calls/bulan
- Tidak semua kecamatan di input akan menghasilkan output (hanya yang valid di Central Java)
- Sesuaikan `MAX_CONCURRENT` di config jika mengalami rate limiting
- Data cuaca diupdate real-time setiap kali script dijalankan