FinGoal Pro (PWA)

Isi (semua file sejajar, tanpa subfolder):
  index.html, manifest.webmanifest, sw.js, dan file *.png

Cara pakai:
  1. Upload semua file ini ke hosting HTTPS (Netlify, Vercel, GitHub Pages, Cloudflare Pages, dll).
     PWA tidak bisa jalan dari file:// — harus HTTPS (atau localhost).
  2. Buka URL-nya di Chrome/Edge (Android/desktop) -> menu "Instal aplikasi",
     atau Safari iOS -> Bagikan -> "Tambahkan ke Layar Utama".
  3. Tes lokal: python3 -m http.server 8000 lalu buka http://localhost:8000

Setiap kali mengubah index.html, naikkan VERSION di sw.js (mis. 'v2') supaya cache terbarui.
Data tetap tersimpan di localStorage perangkat (sama seperti sebelumnya).
