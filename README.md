# katalog-daily-outfit

Web & aset katalog **AI Virtual Try-On** khusus outfit perempuan (`DAILY 001` – `DAILY 012`) dengan antarmuka dark studio.

## Struktur Folder

```text
katalog-daily-outfit/
├── README.md
├── index.html
├── data/
│   └── catalog-daily-outfit.json
└── assets/
    ├── sets/
    │   ├── daily-001.jpg ... daily-012.jpg
    └── items/
        └── daily-001/ ... daily-012/
```

## 1. Upload Aset ke GitHub

1. Buat repository baru di GitHub (misalnya `katalog-daily-outfit`, status **Public** agar bisa diakses jsDelivr CDN).
2. Isi foto set ke `assets/sets/daily-001.jpg` s/d `daily-012.jpg` dan foto per item ke `assets/items/daily-001/` s/d `daily-012/`.
3. Push seluruh folder `katalog-daily-outfit` ke branch `main`:
   ```bash
   git init
   git add .
   git commit -m "init katalog daily outfit"
   git branch -M main
   git remote add origin https://github.com/<USERNAME>/<REPO>.git
   git push -u origin main
   ```

## 2. Cara Pakai Link jsDelivr CDN

Format URL CDN untuk setiap foto set:
```text
https://cdn.jsdelivr.net/gh/<USERNAME>/<REPO>@main/assets/sets/daily-001.jpg
```

**TODO sebelum deploy:**
- Ganti `<USERNAME>` dan `<REPO>` di `data/catalog-daily-outfit.json` (dan fallback di `index.html` jika ada).
- Cek ulang link Shopee yang bertanda `link_warning` (contoh: typo `shoplee.co.id` pada `DAILY 001`).

## 3. Catatan Keamanan Produksi (Gemini API)

- **Jangan hardcode API key Gemini di client (`index.html`)** saat deploy ke produksi.
- Arahkan pemanggilan API Gemini ke **backend / serverless proxy** (misalnya Cloudflare Workers, Vercel Serverless Function, atau Netlify Functions) yang menyimpan `GEMINI_API_KEY` di environment variable server.
- Pada `index.html`, ubah `PROXY_ENDPOINT` ke URL endpoint proxy produksi Anda.
