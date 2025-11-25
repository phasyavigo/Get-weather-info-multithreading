# Panduan Penggunaan

## Instalasi

1. Install dependencies yang diperlukan:
```bash
pip install -r requirements.txt
```

## Menjalankan Program Utama

### Weather Multi-Threading Script

Script utama menggunakan threading untuk mengambil data cuaca secara parallel dari WeatherAPI.

**Lokasi:** `src/weatherMultiThread.py`

**Cara menjalankan:**
```bash
cd src
python weatherMultiThread.py
```

**Input:**
- File: `data/input/kecamatan_jawa_tengah_clean_full.xlsx`
- Berisi daftar kecamatan di Jawa Tengah

**Output:**
- File: `data/output/kecamatan_jawa_tengah_REKAP_threading.xlsx`
- Berisi data cuaca untuk setiap kecamatan yang valid

**Konfigurasi:**
Buka `src/weatherMultiThread.py` dan edit bagian KONFIG:
```python
API_KEY = "your_api_key_here"          # API key dari weatherapi.com
MAX_CONCURRENT = 20                     # Jumlah thread maksimal
TIMEOUT = 10                            # Timeout request dalam detik
```

## Utility Scripts

### Web Scraping Script

**Lokasi:** `scripts/scraping/cobawebskrep.py`

Script untuk scraping daftar kecamatan dari Wikipedia.

**Cara menjalankan:**
```bash
cd scripts/scraping
python cobawebskrep.py
```

**Output:** File JSON dengan daftar kecamatan per kabupaten/kota

### JSON to CSV Converter

**Lokasi:** `scripts/conversion/cobajsontocsv.py`

Script untuk konversi file JSON ke format CSV.

**Cara menjalankan:**
```bash
cd scripts/conversion
python cobajsontocsv.py
```

## Tips

1. **API Key**: Dapatkan API key gratis di [weatherapi.com](https://www.weatherapi.com/)
2. **Rate Limiting**: API gratis memiliki limit request. Sesuaikan `MAX_CONCURRENT` jika terkena rate limit
3. **Data Update**: Data cuaca diupdate real-time setiap kali script dijalankan
