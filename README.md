https://roadmap.sh/projects/weather-app

# 🌤 Weather Web App

Aplikasi cuaca berbasis web yang menampilkan data cuaca real-time berdasarkan lokasi yang dimasukkan pengguna, dibangun dengan HTML, CSS, dan JavaScript menggunakan Visual Crossing Weather API.

## 📸 Tampilan

Terdiri dari beberapa bagian utama:
- Search bar untuk mencari kota / lokasi
- Kartu cuaca utama dengan suhu dan kondisi terkini
- Grid detail cuaca (hujan, angin, tekanan, UV index, dll)
- Scroll 24 jam ke depan

## 🛠️ Dibuat Dengan

- HTML5
- CSS3 (Grid, Flexbox, CSS Variables)
- JavaScript Vanilla (Fetch API)
- [Visual Crossing Weather API](https://www.visualcrossing.com)

## 📁 Struktur Proyek


## 🔑 Cara Mendapatkan API Key

1. Daftar gratis di [visualcrossing.com](https://www.visualcrossing.com)
2. Login → buka halaman [Account](https://www.visualcrossing.com/account)
3. Copy API Key yang tersedia
4. Batas gratis: **1.000 request/hari** tanpa kartu kredit

## 🚀 Cara Menjalankan

1. Clone atau unduh repositori ini
2. Buka `index.html` di VS Code
3. Ganti API Key di baris berikut:
```javascript
const API_KEY = 'ISI_API_KEY_KAMU_DI_SINI';
```

4. Simpan file → `Cmd + S`
5. Buka dengan **Live Server** di VS Code (direkomendasikan)
```bash
git clone https://github.com/username/weather-app.git
cd weather-app
```

> ⚠️ Disarankan membuka menggunakan **Live Server** bukan langsung double-click file, agar fetch API berjalan dengan baik.

## ✨ Fitur

- ✅ Cari cuaca berdasarkan nama kota / lokasi
- ✅ Tampilkan suhu, feels like, kelembaban, angin, visibilitas
- ✅ Kemungkinan hujan dengan progress bar
- ✅ Detail: tutupan awan, tekanan udara, UV index, titik embun
- ✅ Scroll 24 jam ke depan
- ✅ Tombol refresh untuk update data terbaru
- ✅ Ikon cuaca otomatis sesuai kondisi
- ✅ Responsif (mobile & desktop)

## 🌦️ Kondisi Cuaca yang Didukung

| Ikon | Kondisi |
|------|---------|
| ☀️ | Cerah (Clear Day) |
| 🌙 | Malam cerah (Clear Night) |
| ⛅ | Berawan sebagian |
| ☁️ | Mendung |
| 🌧 | Hujan |
| ⛈ | Hujan petir |
| ❄️ | Salju |
| 🌫 | Berkabut |
| 💨 | Berangin |

## ⚠️ Troubleshooting

| Masalah | Solusi |
|---------|--------|
| Loading terus / stuck | Pastikan koneksi internet stabil |
| API key error | Pastikan ada tanda kutip `' '` di API key |
| Lokasi tidak ditemukan | Coba tulis nama kota dalam bahasa Inggris |
| Data tidak muncul | Buka menggunakan Live Server, bukan double-click |
| Limit habis | Cek usage di visualcrossing.com/account |

## 🧪 Test API Key

Buka URL ini di browser (ganti `API_KEY` dengan milik kamu):
