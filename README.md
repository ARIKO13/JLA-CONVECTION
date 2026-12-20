# JLA Convection — Website Katalog

Website statis (1 file `index.html`) untuk **JLA Convection**, layanan konveksi & garment di Limo, Depok. Berisi katalog produk (foto asli produksi + katalog capew/tipe), filter kategori/gender/jenis, detail produk via lightbox, ulasan Google Maps, dan tombol pemesanan WhatsApp.

**Link produksi:** https://jlaconvection.web.id (setelah DNS diarahkan) · https://ariko13.github.io/JLA-CONVECTION/

## Struktur

| File | Fungsi |
|---|---|
| `index.html` | Seluruh website (HTML + CSS + JS + foto produk ter-embed base64) |
| `CNAME` | Domain custom untuk GitHub Pages |

## Update produk & foto (fleksibel)

Semua data produk ada di dalam `index.html`, bagian `var JLA_MEDIA` (foto) dan `var realProducts` (data produk).

- **Tambah/kurangi foto produk**: cukup edit array `gallery` pada produk terkait — jumlah foto **fleksibel** (1, 2, 3, dst). Badge "N Foto" pada kartu, tab galeri di lightbox, dan slideshow hero menyesuaikan otomatis.
- **Foto baru**: simpan sebagai key baru di `JLA_MEDIA` (base64) atau langsung pakai URL gambar.
- **Produk baru**: salin salah satu objek produk, ubah `id`, `name`, `cat`, `gender`, `jenis`, `specs`, dan `gallery`.

Setelah edit, commit & push ke `main` — GitHub Pages otomatis mem-publish ulang.

## Ulasan Google Maps

Rating/ulasan di-fetch dari `ARIKO13/Scraper-Rating-Maps` (`reviews.json`) yang diperbarui otomatis harian oleh GitHub Actions (SerpApi).

## Deployment VPS

Salinan situs juga dijalankan di VPS (nginx/HTTP server internal). VPS menarik file ini dari repo GitHub:

```bash
cd /root/jla-www && git pull
```

## Domain

DNS jlaconvection.web.id dikelola di panel registrar. Arahkan ke GitHub Pages (lihat dokumentasi deployment) atau ke IP publik VPS.
