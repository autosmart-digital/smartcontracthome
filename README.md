# SmartBuild 3.0

Platform Pengelolaan Proyek Konstruksi Digital, Kontrak Pintar, BIM 3D, dan Escrow Bertahap dengan Multi-Role RBAC & MFA.

## Menjalankan Secara Lokal

```bash
npm install
npm run dev
```

Aplikasi berjalan di `http://localhost:3000`.

## Deploy ke GitHub Pages

Repositori ini sudah dilengkapi konfigurasi build relatif (`base: './'`), SPA fallback `404.html`, mesin penyimpanan browser otomatis (`localStorage`) saat berjalan statis, dan workflow GitHub Actions (`.github/workflows/deploy.yml`).

1. Push proyek ke branch `main` di repositori GitHub Anda.
2. Buka **Settings → Pages** pada repositori GitHub.
3. Pada bagian **Build and deployment → Source**, pilih **GitHub Actions**.
4. Setiap push ke `main` akan otomatis membangun dan mempublikasikan situs tanpa layar kosong.

## Deploy ke Vercel (`*.vercel.app`)

Repositori ini sudah dilengkapi berkas `vercel.json`.

1. Login ke [vercel.com](https://vercel.com) dan pilih **Add New Project**.
2. Import repositori GitHub proyek ini.
3. Vercel otomatis mendeteksi preset **Vite** (`npm run build` → output `dist`).
4. Klik **Deploy** untuk langsung aktif di domain `*.vercel.app`.
