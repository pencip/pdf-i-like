# Catatan Menjalankan I-LIKE PDF

## Struktur
- `backend/`  : Laravel 13 (API konversi file). `artisan` ada di sini, bukan di root.
- `frontend/` : React + TypeScript (`.tsx`) + Vite. Ini tampilan web-nya.

## Cara Menjalankan (2 terminal)

```bash
# Terminal 1 - Backend
cd /opt/lampp/htdocs/i-like-pdf/backend
php artisan serve            # http://127.0.0.1:8000 (atau 8001 kalau 8000 dipakai)

# Terminal 2 - Frontend
cd /opt/lampp/htdocs/i-like-pdf/frontend
npm run dev                  # cek port di output terminal
```

cd /opt/lampp/htdocs/i-like-pdf/frontend
    npm run dev -- --port=5173



Buka tampilan web di alamat yang muncul dari `npm run dev` (contoh: `http://localhost:5173`).

## Catatan Penting
- Error `Could not open input file: artisan` berarti kamu menjalankan dari root. Masuk ke `backend/` dulu.
- Halaman "Laravel 13" di port 8000/8001 hanya halaman welcome bawaan, bukan tampilan aplikasi.
- Tampilan aplikasi dijalankan lewat `npm run dev`, bukan Laravel.
- `Failed to listen on 127.0.0.1:8000 (Address already in use)` : port dipakai proses lain, Laravel otomatis pindah ke 8001. Cek dengan `lsof -i :8000`.
- Kalau `localhost:3000` menampilkan project lain (Djixtra), port itu dipakai project lain. Pakai port yang tertera di output Vite, atau `npm run dev -- --port=5173`.
- `/favicon.ico` gagal di log itu normal, hanya karena favicon belum ada.
- Beda dengan `pos_resto`: di sana Laravel ada di root dan tampilannya Blade, jadi cukup `php artisan serve`.
- Kalau `vendor/` tidak ada: `composer install`. Kalau `.env` belum ada: `cp .env.example .env && php artisan key:generate`.

