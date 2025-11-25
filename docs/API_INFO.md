# Informasi WeatherAPI

## Tentang WeatherAPI.com

Project ini menggunakan [WeatherAPI.com](https://www.weatherapi.com/) untuk mendapatkan data cuaca real-time.

## Mendapatkan API Key

1. Kunjungi [weatherapi.com](https://www.weatherapi.com/)
2. Klik **Sign Up** dan buat akun gratis
3. Setelah login, API key Anda akan ditampilkan di dashboard
4. Copy API key dan masukkan ke file `src/weatherMultiThread.py`

## Free Plan Limits

- **Request per bulan:** 1,000,000 calls
- **Request per menit:** Unlimited
- **Historical data:** 7 hari terakhir
- **Forecast:** 3 hari ke depan

## Endpoint yang Digunakan

### Current Weather API

**URL:** `http://api.weatherapi.com/v1/current.json`

**Parameters:**
- `key`: API key Anda
- `q`: Nama lokasi (kecamatan)
- `aqi`: Air quality data (no)

**Response Data yang Diambil:**
- `last_updated`: Waktu update terakhir
- `temp_c`: Suhu dalam Celsius
- `humidity`: Kelembapan udara (%)
- `condition.text`: Kondisi cuaca
- `wind_kph`: Kecepatan angin (km/jam)
- `wind_dir`: Arah angin
- `uv`: Indeks UV

## Filter Location

Script memfilter hasil untuk memastikan lokasi berada di Central Java (Jawa Tengah):

```python
if data["location"].get("region") != "Central Java":
    return None
```

## Error Handling

Script menangani berbagai error:
- **Timeout**: Request timeout setelah 10 detik
- **HTTP Error**: Status code selain 200
- **Invalid Data**: Respon tanpa data cuaca
- **Wrong Region**: Lokasi bukan di Jawa Tengah

## Rate Limiting

Untuk menghindari rate limiting:
- Gunakan `BoundedSemaphore` untuk membatasi concurrent requests
- Default `MAX_CONCURRENT = 20`
- Implementasi retry logic dengan backoff

## Dokumentasi Lengkap

Untuk dokumentasi API lengkap, kunjungi:
https://www.weatherapi.com/docs/
