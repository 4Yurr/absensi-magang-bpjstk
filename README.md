# Absensi Mahasiswa Magang

Sistem absensi mahasiswa magang BPJS Ketenagakerjaan. Peserta dapat tap kartu RFID atau scan wajah. Kedua jalur mencatat Check-In dan Check-Out melalui Supabase.

## Laporan proyek

Unduh PDF dari menu **Laporan** setelah login di aplikasi atau langsung dari repositori. [Laporan Proyek Absensi Mahasiswa Magang](public/laporan-proyek-absensi-magang.pdf)

## Struktur proyek

- `src/` memuat dashboard React, koneksi MQTT, autentikasi, dan pencatatan melalui Supabase.
- `face-api/` memuat FastAPI, pengenalan wajah InsightFace, dan alat impor roster.
- `public/` memuat PDF laporan yang disalin ke output build Vite.

## Menjalankan layanan

Frontend produksi berjalan di Vercel. Isi `VITE_SUPABASE_URL`, `VITE_SUPABASE_ANON_KEY`, dan `VITE_FACE_API_URL` di konfigurasi Production. URL Face API harus berupa alamat HTTPS yang dapat dijangkau browser. Untuk pengembangan lokal, salin `.env.example` ke `.env.local`, isi nilainya, lalu jalankan `npm ci` dan `npm run dev`.

Untuk menyiapkan API dari folder utama proyek di PowerShell, siapkan database embedding tepercaya dan jalankan:

```powershell
Set-Location .\face-api
py -3.11 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

Untuk menjalankan API dari folder `face-api`:

```powershell
$env:FACE_API_ALLOWED_ORIGINS = "https://absensi-rfid-facerecognition.vercel.app"
.\.venv\Scripts\python.exe -m uvicorn main:app --host 0.0.0.0 --port 8000
```

Atur `FACE_DATABASE_PATH` jika file database ditempatkan di luar lokasi bawaan. Atur broker dan prefix RFID melalui menu **Koneksi**. Jalankan `npm test` dan `npm run build` dari folder utama untuk memeriksa frontend.
