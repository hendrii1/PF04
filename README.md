# Routing and Bundling Asset di Laravel — Pemrograman Framework (Modul 03)

**Pengembang:**
- **Nama:** Muhammad Hendri Adi Fardana
- **NIM:** `1204220127`
- **Kelas:** `IS-05-01` — S1 Sistem Informasi, Telkom University Surabaya

---

## Ringkasan & Highlight Proyek

Praktikum pengembangan web **Laravel** (`laravel10`) yang mencakup *asset bundling* dengan **Vite**, integrasi **Bootstrap** dan **Bootstrap Icons**, serta berbagai jenis *routing* dan fitur rute di Laravel.

- **Bundling & UI:** Mengompilasi aset *frontend* via Vite (`npm run build` & `npm run dev`) dan memasang Bootstrap serta Bootstrap Icons.
- **Jenis & Fitur Routing:** Mempraktikkan *basic routing*, *view route* (dengan pengiriman data), *controller route* (`RouteController`), *redirect route*, *required & optional route parameters*, *regular expression constraints* (`[A-Za-z]+`), *named route*, *route priority*, *fallback route*, dan *route groups* (`prefix('admin')` & `name('admin.')`).
- **Manajemen Rute & Tugas:** Mengecek daftar rute (`php artisan route:list`), menjalankan *route cache/clear*, serta menambahkan halaman *clone* Bootstrap (`/tugasclone`) pada `resources/sass/app.scss` dan Blade view.

## Tautan & Teknologi

- **Repository GitHub:** `https://github.com/hendrii1/PF04`
- **Teknologi:** Laravel (`v10.46.0`), PHP, Blade, Vite (`v5.1.6`), Bootstrap, Bootstrap Icons

## Menjalankan Proyek

1. Pasang dependensi dan *build/dev* aset *frontend*:
   ```bash
   composer install
   npm install
   npm run dev