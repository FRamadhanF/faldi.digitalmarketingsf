# Portofolio Digital Marketing – Faldi Ramadhan Firmansyah

Portofolio sertifikasi Digital Marketing (10 unit kompetensi, brand SF Computer Rescue). Situs statis satu halaman: HTML, CSS, JavaScript, dan gambar tertanam di satu file, tanpa build step.

## Struktur

```
portfolio-faldi/
├── index.html   # seluruh halaman (gambar sudah tertanam)
├── vercel.json  # pengaturan Vercel
├── .gitignore
└── README.md
```

## Fitur

- Responsif untuk HP, tablet, dan desktop; mode terang/gelap.
- Navigasi 10 unit dengan penanda unit aktif dan garis progres.
- Animasi muncul saat di-scroll, angka naik, dan kata berganti di bagian atas.
- Tab (bisa dengan panah keyboard), langkah iklan bertahap, perbesar gambar, salin pesan WhatsApp.
- Mengikuti pengaturan "kurangi gerakan" pada perangkat.

## Jalankan lokal

Buka `index.html` di browser, atau:

```bash
python3 -m http.server 3000
```

## Deploy

1. Buat repo di GitHub, lalu dari folder ini:
   ```bash
   git init
   git add .
   git commit -m "Portofolio digital marketing"
   git branch -M main
   git remote add origin https://github.com/USERNAME/NAMA-REPO.git
   git push -u origin main
   ```
2. Buka vercel.com, masuk dengan akun GitHub, klik **Add New → Project**, pilih repo.
3. Framework Preset: **Other**. Kosongkan Build Command dan Output Directory, lalu **Deploy**.

Setiap `git push` ke `main` akan memperbarui situs otomatis.
