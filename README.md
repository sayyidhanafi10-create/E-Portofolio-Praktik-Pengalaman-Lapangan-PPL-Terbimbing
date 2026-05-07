# E-Portofolio PPL Terbimbing

Website E-Portofolio untuk Program Praktik Pengalaman Lapangan (PPL) Terbimbing di Universitas Negeri Yogyakarta.

## 📋 Informasi

- **Nama Mahasiswa**: Muhammad Sayyid Hanafi
- **NIM**: 25105260622
- **Program**: Program Profesi Guru (Calon Guru) Tahun 2026
- **Prodi**: Ilmu Pengetahuan Sosial
- **Universitas**: Universitas Negeri Yogyakarta
- **Sekolah PPL**: SMP Negeri 9 Yogyakarta

## 🎨 Desain

Website ini menggunakan tema biru tua yang elegan dengan aksen kuning emas. Desain responsif dan mudah digunakan di berbagai perangkat.

### Palet Warna

- **Biru Tua Primer**: `#003d7a`
- **Biru Tua Gelap**: `#001f47`
- **Biru Tua Terang**: `#0052a3`
- **Aksen Emas**: `#ffc107`

## 📑 Halaman

### 1. **Beranda**
Halaman utama yang menampilkan:
- Foto rektorat Universitas Negeri Yogyakarta
- Foto background halaman beranda
- Deskripsi PPL Terbimbing
- Ikon navigasi untuk 4 halaman utama (Profil, Pembelajaran, Artefak, Refleksi)
- Peta lokasi SMP Negeri 9 Yogyakarta

### 2. **Profil Mahasiswa**
Menampilkan:
- Foto profil mahasiswa
- Perkenalan dan latar belakang
- Asal daerah (Blitar)
- Inspirasi dan tujuan menjadi guru
- Visi dan misi
- Kompetensi yang ingin dibangun
- Karakter profesional yang ingin dikembangkan

### 3. **Pembelajaran**
Dokumentasi pembelajaran dengan 3 siklus:
- **Siklus 1**: Laporan lengkap praktik mengajar
  - Deskripsi kegiatan
  - Strategi pembelajaran
  - Analisis kelebihan dan kelemahan
  - Refleksi pengalaman
  - Rencana perbaikan
  - Kesimpulan

### 4. **Artefak**
Kumpulan file dan dokumen:
- Silabus pembelajaran
- RPP (Rencana Pelaksanaan Pembelajaran)
- LKPD (Lembar Kerja Peserta Didik)
- Instrumen penilaian
- Media pembelajaran
- Dokumentasi pembelajaran

### 5. **Refleksi & Penilaian**
Evaluasi dan masukan:
- Penilaian dari guru pembimbing
- Refleksi diri mahasiswa
- Rencana pengembangan diri

## 🛠️ Struktur File

```
E-Portofolio-Praktik-Pengalaman-Lapangan-PPL-Terbimbing/
├── index.html                    # File HTML utama
├── css/
│   └── style.css                # Stylesheet utama
├── js/
│   └── script.js                # JavaScript interaktif
├── images/
│   ├── hero-background.jpg      # Background halaman beranda
│   ├── rektorat-uny.jpg         # Foto rektorat UNY
│   └── profil-photo.jpg         # Foto profil mahasiswa
└── README.md                    # File dokumentasi
```

## 📦 Cara Menggunakan

### 1. Upload Gambar

Letakkan gambar Anda di folder `images/`:
- `hero-background.jpg` - Background untuk halaman beranda
- `rektorat-uny.jpg` - Foto rektorat Universitas Negeri Yogyakarta
- `profil-photo.jpg` - Foto profil pribadi Anda

### 2. Membuka Website

- Buka file `index.html` di browser
- Atau gunakan local server seperti Live Server di VS Code

### 3. Navigasi

Gunakan menu navigasi di atas untuk berpindah ke halaman yang berbeda, atau klik ikon di halaman beranda.

## ✨ Fitur

- ✅ Desain responsif (mobile, tablet, desktop)
- ✅ Navigasi yang smooth dan intuitif
- ✅ Animasi dan transisi yang elegan
- ✅ Struktur semantik HTML5
- ✅ CSS Grid dan Flexbox
- ✅ JavaScript interaktif tanpa dependency eksternal
- ✅ Warna yang dapat dikustomisasi
- ✅ Aksesibilitas yang baik

## 🎯 Panduan Kustomisasi

### Mengubah Warna

Edit file `css/style.css` bagian `:root`:

```css
:root {
    --primary-color: #003d7a;
    --primary-dark: #001f47;
    --primary-light: #0052a3;
    --accent-color: #ffc107;
    /* ... */
}
```

### Mengubah Konten

Edit file `index.html` untuk mengubah teks, informasi, atau menambahkan konten baru.

### Menambahkan Siklus Pembelajaran

Tambahkan tab baru di bagian pembelajaran:

```html
<button class="siklus-btn" data-siklus="4">Siklus 4</button>
```

Dan tambahkan konten:

```html
<div class="siklus-tab" id="siklus-4">
    <!-- Konten siklus 4 -->
</div>
```

## 📱 Responsif Design

Website ini telah dioptimalkan untuk:
- Desktop (1200px keatas)
- Tablet (768px - 1199px)
- Mobile (dibawah 768px)
- Small phone (dibawah 480px)

## 🔗 Link Penting

- [Lokasi PPL - Google Maps](https://maps.app.goo.gl/L3nan6HrkGzCR6FH9?g_st=ic)
- [Universitas Negeri Yogyakarta](https://www.uny.ac.id)
- [SMP Negeri 9 Yogyakarta](https://smpn9yogyakarta.sch.id)

## 📝 Catatan

- Semua gambar harus diletakkan di folder `images/`
- Pastikan nama file gambar sesuai dengan yang ada di HTML
- Untuk performa optimal, kompres gambar sebelum upload
- File CSS dan JS sudah dioptimalkan untuk performa

## 🌐 Browser Support

- Chrome (versi terbaru)
- Firefox (versi terbaru)
- Safari (versi terbaru)
- Edge (versi terbaru)

## 📄 Lisensi

Proyek ini adalah portofolio pribadi untuk kebutuhan PPL Terbimbing.

## 📞 Kontak

- Email: sayyidhanafi@student.uny.ac.id
- NIM: 25105260622
- Institusi: Universitas Negeri Yogyakarta

---

**Dibuat dengan ❤️ untuk Program Profesi Guru 2026**
