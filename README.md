# Demo Semhas — Modul Donasi Terintegrasi Rekyndness.id

Materi demo Sidang Hasil / Tugas Akhir: **slide presentasi berbasis web (landscape, efek 3D)** dan **video presentasi (.mp4)** untuk modul donasi terintegrasi pada platform **Rekyndness.id**, dengan integrasi **API Agregator Pengiriman (Everpro)** dan **Payment Gateway (Midtrans)**.

> Implementasi Modul Donasi Terintegrasi dengan API Agregator Pengiriman dan Payment Gateway pada Platform Rekyndness.id untuk Mendukung Distribusi Donasi Mainan Paska-Pakai.

---

## Isi Repository

| File | Keterangan |
|------|------------|
| `index.html` | Slide presentasi web 7 halaman, landscape, dengan transisi & efek 3D (glassmorphism, parallax). Buka langsung di browser. |
| `Demo_Semhas_3D.mp4` | Versi video presentasi (~28 detik, 1280x720) — bisa diputar tanpa browser / diembed ke PowerPoint. |
| `img_cover.png`, `img_track.png`, `img_impact.png` | Ilustrasi pendukung slide. |
| `.github/workflows/pages.yml` | Workflow auto-deploy ke GitHub Pages setiap kali push ke branch `main`. |

---

## Cara Melihat

### Lokal
Unduh repo, lalu buka `index.html` dengan double-click di browser (Chrome/Edge/Firefox). Navigasi:
- Panah kiri/kanan, klik tombol, atau dot di bawah untuk berpindah slide.
- Tekan `F` untuk fullscreen.

### Online (GitHub Pages)
Setelah di-push ke GitHub:
1. Buka **Settings -> Pages**.
2. Bagian **Build and deployment -> Source**, pilih **GitHub Actions**.
3. Workflow `pages.yml` akan otomatis men-deploy situs. Link publik muncul di tab **Actions** atau di **Settings -> Pages** (format: `https://USERNAME.github.io/NAMA-REPO/`).

Alternatif tanpa workflow: **Settings -> Pages -> Deploy from a branch -> `main` / `root`**.

---

## Cara Push Pertama Kali

```bash
git init
git add .
git commit -m "Initial commit: slide & video demo Semhas Rekyndness.id"
git branch -M main
git remote add origin https://github.com/USERNAME/NAMA-REPO.git
git push -u origin main
```

Ganti `USERNAME` dan `NAMA-REPO` sesuai repo kamu.

---

## Teknologi

- **Slide web:** HTML, CSS, JavaScript (tanpa dependency, satu file).
- **Video:** dirender dari komponen React via Remotion, output H.264 `.mp4`.
- **Platform yang didemokan:** Laravel + React + Inertia.js, SQLite/MySQL; integrasi Everpro & Midtrans.

---

## Penulis

**Arya Isnaidi** — 0110222146 
Teknik Informatika, STT Terpadu Nurul Fikri, 2026
