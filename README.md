# Budgeting for Anak Kos (PWA)

Cara pasang di Android:

1. Upload SEMUA file dalam folder ini ke hosting HTTPS. Pilihan gratis:
   - Netlify Drop: buka https://app.netlify.com/drop lalu seret folder ini.
   - GitHub Pages: buat repo, upload file, aktifkan Settings > Pages.
2. Buka link-nya di Chrome Android.
3. Tap menu (⋮) > "Install app" atau "Tambahkan ke layar utama".
4. Ikon "Budgeting" muncul di layar utama dan bisa dibuka seperti aplikasi biasa, tanpa address bar.

Catatan:
- Install hanya bisa lewat HTTPS (atau localhost). Membuka file langsung dari HP tidak bisa di-install.
- Data tersimpan di localStorage per domain. Kalau pindah domain, data lama tidak ikut.
- Setelah dibuka sekali, aplikasi bisa dipakai offline.
- Setiap kali mengubah file, naikkan CACHE di sw.js (mis. 'budgeting-anak-kos-v2') agar pengguna mendapat versi terbaru.
