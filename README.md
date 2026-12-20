# Dark Premium Portfolio — Vercel

Website portofolio statis, responsif, tanpa framework dan siap dipublikasikan gratis di Vercel.

## Sebelum publish
1. Ganti `Your Name` dan inisial `YN` di `index.html`.
2. Ganti link WhatsApp, Instagram, dan email di bagian Contact.
3. Ganti visual placeholder pada bagian Selected Work dengan foto/video proyek asli. Bisa memakai gambar lokal di folder `assets/`.
4. Sesuaikan deskripsi About dan layanan jika diperlukan.

## Publish gratis melalui Vercel
1. Buat akun di https://vercel.com (bisa login dengan GitHub).
2. Buat repository baru di https://github.com dan upload isi folder ini (`index.html`, `style.css`, `script.js`).
3. Di Vercel pilih **Add New → Project**, lalu import repository GitHub tersebut.
4. Untuk website statis ini, Framework Preset pilih **Other**. Build Command dan Output Directory bisa dikosongkan; Root Directory gunakan default.
5. Klik **Deploy**. Vercel akan memberi URL gratis seperti `nama-project.vercel.app`.
6. Setiap perubahan yang di-push ke GitHub akan otomatis di-deploy ulang.

## Alternatif tanpa GitHub
Di dashboard Vercel, gunakan opsi deploy project melalui Vercel CLI atau metode upload/deploy yang tersedia pada akun saat ini. Alur GitHub adalah cara paling mudah untuk pemula dan mendukung update otomatis.
