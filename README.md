# 🎬 YT AutoClipper — Browser Edition

> **Potong video YouTube jadi clip pendek — langsung di browser, tanpa server, 100% gratis.**

🔗 **Live Demo:** `https://USERNAME.github.io/yt-autoclip`

![Static](https://img.shields.io/badge/Hosting-GitHub%20Pages-blue?style=flat-square)
![No Server](https://img.shields.io/badge/Server-Tidak%20Perlu-green?style=flat-square)
![License](https://img.shields.io/badge/License-MIT-yellow?style=flat-square)

---

## ✨ Fitur

- 🤖 **AI deteksi momen** — analisis energi audio untuk temukan bagian paling menarik
- ✂️ **Potong otomatis** — FFmpeg.wasm memotong video langsung di browser
- 📱 **Crop 9:16** — format vertikal siap upload TikTok/Reels/Shorts
- 💬 **Subtitle otomatis** — timestamp dibakar ke video
- ▶️ **Preview langsung** — hover untuk play, klik untuk fullscreen
- ⬇️ **Download** — satu per satu atau semua sekaligus
- 🔒 **100% privat** — video tidak pernah keluar dari perangkatmu

---

## 🚀 Deploy ke GitHub Pages (5 menit)

### Cara 1: Via GitHub Web (Paling Mudah)

1. Buka [github.com/new](https://github.com/new)
2. Beri nama repo: `yt-autoclip`
3. Centang **"Add a README file"**, klik **Create repository**
4. Klik **"uploading an existing file"**
5. Upload file `index.html` dari folder ini
6. Klik **Commit changes**
7. Buka **Settings → Pages → Branch: main → Save**
8. Tunggu ~1 menit → akses di `https://USERNAME.github.io/yt-autoclip`

### Cara 2: Via Git CLI

```bash
git clone https://github.com/USERNAME/yt-autoclip.git
cd yt-autoclip
cp /path/to/index.html .
git add index.html
git commit -m "🎬 Add YT AutoClipper browser edition"
git push origin main
# Aktifkan GitHub Pages di Settings → Pages
```

---

## 📖 Cara Pakai

### Download Video dari YouTube dulu:

```bash
# Install yt-dlp (sekali saja)
pip install yt-dlp

# Download video
yt-dlp -f "best[ext=mp4]" "https://youtube.com/watch?v=VIDEO_ID"
```

Atau gunakan [cobalt.tools](https://cobalt.tools) — download via browser tanpa install apapun.

### Lalu di YT AutoClipper:
1. **Upload** file video (drag & drop)
2. **Atur** jumlah clip dan durasi
3. **Klik Analisis & Buat Clip**
4. **Download** clip yang dihasilkan

---

## 🛠 Tech Stack

| Komponen | Teknologi |
|---|---|
| Hosting | GitHub Pages (gratis) |
| Video processing | FFmpeg.wasm |
| AI deteksi momen | Web Audio API + algoritma energi |
| UI | HTML/CSS/JS murni |
| Dependencies | Nol (zero npm, zero framework) |

---

## 📄 Lisensi

MIT — bebas dipakai, dimodifikasi, didistribusikan.
