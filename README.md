# Website Profil SMK Brawijaya

Website profil sekolah sederhana, responsif, dan elegan. Dibuat dengan HTML, CSS, dan JavaScript murni dalam satu file `index.html` (tanpa framework atau proses build).

## Menjalankan secara lokal
1. Ekstrak ZIP.
2. Buka folder `smk-brawijaya-website`.
3. Klik dua kali `index.html` atau buka melalui browser.

## Deploy ke GitHub
1. Buat repository baru di GitHub, misalnya `website-smk-brawijaya`.
2. Upload `index.html`, `README.md`, dan `vercel.json` ke repository.
3. Commit perubahan.

## Deploy ke Vercel
1. Masuk ke https://vercel.com dan login menggunakan GitHub.
2. Pilih **Add New → Project**.
3. Import repository `website-smk-brawijaya`.
4. Framework Preset pilih **Other**.
5. Biarkan Build Command dan Output Directory kosong/default (website statis).
6. Klik **Deploy**.

## Bagian yang perlu diganti sebelum dipublikasikan
- Nama program keahlian, statistik, sejarah, berita, alamat, nomor telepon, dan email masih contoh/dummy.
- Tombol WhatsApp menggunakan nomor contoh `6281234567890`. Ganti dengan nomor resmi sekolah.
- Foto memakai URL Unsplash sehingga memerlukan koneksi internet. Ganti dengan foto resmi sekolah jika sudah tersedia.
- Logo huruf “B” adalah logo teks sementara, bukan logo resmi.

## Catatan
Tidak membutuhkan `npm install`, Node.js, database, atau konfigurasi build. `vercel.json` mengatur fallback sederhana untuk halaman statis.
