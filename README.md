# SNC Cinematic — Website & Sistem Booking Anti-Bentrok

Paket ini sudah siap diunggah ke **GitHub Pages** dan dihubungkan ke **Google Sheets** + **Google Calendar** secara gratis menggunakan Google Apps Script.

## 1. Upload ke GitHub & Onlinekan (GitHub Pages)
1. Buat repositori baru di GitHub (misalnya `snc-cinematic`), pilih **Public**.
2. Unggah semua isi folder ini (`index.html`, `logo.jpg`, semua file `.mp4` & `.jpg`, `.nojekyll`, `backend/`, `README.md`) ke root repositori.
3. Buka tab **Settings → Pages**.
4. Di bagian **Build and deployment**, pilih:
   - **Source**: `Deploy from a branch`
   - **Branch**: `main` / `/ (root)` → klik **Save**.
5. Tunggu 1–2 menit, website langsung online di `https://<username>.github.io/snc-cinematic/`.

## 2. Aktifkan Backend Google Sheets & Google Calendar
Spreadsheet sudah dibuat otomatis:
- **SNC Cinematic — Data Booking Klien**: https://docs.google.com/spreadsheets/d/1D1ypKJ21hfdSdNR-ZzprHNYePx1DnFoWRIWEbZsvd4Q/edit

Langkah aktivasi:
1. Buka spreadsheet tersebut, lalu klik menu **Ekstensi → Apps Script**.
2. Hapus kode default, lalu tempel seluruh isi file `backend/Code.gs`.
3. Klik **Simpan** (`Ctrl+S`).
4. Klik tombol **Deploy → New deployment**:
   - Pilih ikon gerigi → **Web app**
   - **Execute as**: `Me`
   - **Who has access**: `Anyone`
5. Klik **Deploy** → beri izin akses Google Sheets & Calendar (jika muncul peringatan *unverified app*, klik *Advanced → Go to ...*).
6. Salin **Web app URL** yang berakhiran `/exec`.

## 3. Hubungkan Website ke Backend
1. Buka file `index.html`, cari baris:
   ```js
   const BACKEND_URL = '';
   ```
2. Tempel URL Web App tadi di antara tanda kutip, contoh:
   ```js
   const BACKEND_URL = 'https://script.google.com/macros/s/AKfycb.../exec';
   ```
3. Simpan dan unggah ulang (`commit` / `push`) `index.html` ke GitHub.

Selesai! Setiap kali klien memilih tanggal, website otomatis mengecek Google Calendar. Jika ada jadwal yang sudah terisi (dan bentrok dengan durasi paket), jam tersebut otomatis ditolak sehingga tidak ada booking yang tabrakan.
