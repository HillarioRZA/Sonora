<div align="center">
  <img src="assets/logo.png" alt="Sonora Logo" width="136" height="136" />
  <h1>Sonora</h1>
  <p><strong>Pemutar Musik Offline Hi-Res, Liquid Glass, Sonora Wrapped, Smart Vibe Shuffle, Lirik Karaoke Per Huruf &amp; Sonora Connect (Windows Desktop &amp; Android)</strong></p>
  <p>
    <a href="https://github.com/HillarioRZA/Sonora/releases/latest">
      <img alt="Latest Release" src="https://img.shields.io/badge/Download%20Release-v1.5.0-F2A66B?style=for-the-badge&labelColor=07090E" />
    </a>
  </p>
  <p>
    <img alt="Platform" src="https://img.shields.io/badge/Platform-Windows%2010%2F11%20x64%20%7C%20Android%207.0%2B%20arm64-38BDF8?style=flat-square&labelColor=07090E" />
    <img alt="Audio" src="https://img.shields.io/badge/Audio-24--bit%2F192kHz%20FLAC%20%7C%20Pure%20Bypass-34D399?style=flat-square&labelColor=07090E" />
    <img alt="DSP" src="https://img.shields.io/badge/DSP-AutoEQ%2010--Band%20%7C%20ReplayGain%20--14%20LUFS-34D399?style=flat-square&labelColor=07090E" />
    <img alt="Connect" src="https://img.shields.io/badge/Sonora%20Connect-Wi--Fi%20LAN%20%2B%20Tailscale-F2A66B?style=flat-square&labelColor=07090E" />
  </p>
  <p>
    <a href="#unduh-aplikasi-sonora-v150">Unduh Aplikasi</a>
    &nbsp;&bull;&nbsp;
    <a href="#pembaruan--perbaikan-v150">Catatan v1.5.0</a>
    &nbsp;&bull;&nbsp;
    <a href="#lokasi-penyimpanan-lagu-backup--binari">Lokasi Storage &amp; Bin</a>
    &nbsp;&bull;&nbsp;
    <a href="#spesifikasi-minimum--rekomendasi">Spesifikasi Minimum</a>
    &nbsp;&bull;&nbsp;
    <a href="#tutorial-lengkap-sonora-connect-handoff--remote">Tutorial Sonora Connect</a>
    &nbsp;&bull;&nbsp;
    <a href="#kompatibilitas-os-android--hp-low-end">Kompatibilitas OS &amp; HP Lawas</a>
  </p>
</div>

---

## Unduh Aplikasi (Sonora v1.5.0)

Repositori ini merupakan **Pusat Distribusi Rilis & Pembaruan Otomatis (Auto-Updater Hub)** untuk aplikasi **Sonora**. Pilih paket instalasi sesuai perangkat Anda:

| Platform | File Installer / Paket | Ukuran | Keterangan |
| :--- | :--- | :--- | :--- |
| **Windows Desktop (64-bit)** | [**`Sonora-Setup-v1.5.0-Windows-x64.exe`**](https://github.com/HillarioRZA/Sonora/releases/download/v1.5.0/Sonora-Setup-v1.5.0-Windows-x64.exe) | **17.82 MB** | Installer mandiri Windows 10/11 x64 + pilihan bebas folder Instalasi & folder Data (Storage & Bin) |
| **Android (64-bit ARM)** | [**`Sonora-v1.5.0-Android-arm64.apk`**](https://github.com/HillarioRZA/Sonora/releases/download/v1.5.0/Sonora-v1.5.0-Android-arm64.apk) | **28.17 MB** | APK rilis resmi bertanda tangan keystore permanen (mendukung update langsung tanpa uninstall) |
| **Semua Rilis & Catatan Versi** | [**Halaman GitHub Releases**](https://github.com/HillarioRZA/Sonora/releases) | - | Riwayat versi lengkap & catatan pembaruan |

> **Penting untuk Pengguna Sonora Connect**: Perbarui **keduanya** (Windows Desktop `.exe` **dan** Android `.apk`) ke **v1.5.0** agar sinkronisasi media player, transfer lagu otomatis lintas perangkat, dan pemilih 1 perangkat berjalan optimal.

> **Pembaruan Otomatis Dalam Aplikasi (In-App Auto-Update)**: Jika Anda sudah memasang Sonora versi sebelumnya, cukup buka aplikasi (atau tekan **Cek Pembaruan** di **Pengaturan**), lalu tekan **Perbarui** ketika popup pembaruan muncul.

---

## Pembaruan & Perbaikan (v1.5.0)

### 1. Perombakan UI/UX Liquid Glass & Performa
- **Tema Obsidian Black & Molten Ember (Dark) + Warm Alabaster & Burnt Ember (Light)** dengan pembatas kaca lembut yang lebih nyaman di mata.
- **Performa Jauh Lebih Halus**: Pemisahan pembaruan progres pemutar (`playbackTickNotifier`), cache tema, pengurangan beban blur kaca, dan penghapusan pemeriksaan file sinkron saat render daftar lagu.
- **Navigasi & Interaksi Baru**:
  - Tombol kembali Android (`Back`) kini kembali ke halaman sebelumnya tanpa langsung keluar aplikasi.
  - Header pencarian dan kontrol atas tetap di tempat (*fixed header*) saat menggulir daftar lagu.
  - Halaman **Buat Playlist** penuh (*full-screen*) yang langsung membuka pemilihan lagu setelah selesai dibuat.
  - Tombol **Like/Favorit** dihapus dan diganti tombol **Putar (Play)** langsung di tiap lagu; tab filter di halaman **Semua Lagu** dihilangkan dan tombol **Acak** hanya mengaktifkan/menonaktifkan mode shuffle.
  - Tahan & geser (*hold & drag*) untuk mengatur urutan lagu di playlist; tahan (*long-press*) kartu playlist untuk membuka menu Edit, **Ubah Cover Playlist**, dan Hapus.
  - Pencarian katalog online berjalan otomatis mengikuti ketikan (dengan delay/debounce) dan otomatis dibersihkan saat keluar dari halaman **Cari**.
  - Satu tombol **Urutkan** modern dengan arah **ASC / DESC**.
  - **Impor Playlist**, **Pindai Audio Lokal**, dan **Pengaturan Mesin Unduhan** ditampilkan sebagai popup langsung sehingga menu **Pengaturan** lebih ringkas.
  - Pengaturan bahasa konsisten **Bahasa Indonesia / English**.

### 2. Sonora Wrapped (Kilas Balik Sonora)
- Cerita vertikal interaktif 7 slide dengan kartu artis **3D flip**, daftar **Top 5 Lagu** ramah gestur swipe + tombol **Lihat Semua**, serta slide **Top Genres**.
- **Backsound Dinamis Independen**: Audio latar otomatis menyesuaikan lagu top, artis, dan genre pada pemutar terpisah tanpa mengganggu antrean musik utama.

### 3. Genre, Antrean Editable, & Perbaikan Play Count
- **Perbaikan Play Count (`1x`)**: Penghitungan jumlah putar kini berbasis timer real-time sehingga riwayat pemutaran lagu bertambah akurat melampaui `1x` (termasuk pemutaran penuh, gapless, skip, dan latar belakang).
- **Manajer Antrean (Queue) Editable**: Urutkan ulang (*drag & reorder*), hapus item, kosongkan, putar berikutnya, dan tambah lagu langsung ke antrean di Desktop maupun Mobile.
- **Penyimpanan & Analisis Genre Lokal**: Membaca tag genre file lokal (FLAC/MP3/M4A/OGG) dan melengkapi genre yang kosong tanpa menghapus atau mengunduh ulang lagu.

### 4. Smart Vibe Shuffle (Perbaikan Reset Queue & Lagu Berulang)
- Urutan acak otomatis menganalisis energi, bobot bass, kecerahan audio, dan genre agar perpindahan lagu tetap mulus tanpa perubahan mood drastis.
- Menekan tombol **Putar** pada lagu tertentu saat Shuffle aktif tetap mempertahankan Shuffle dengan lagu tersebut sebagai jangkar vibe awal.
- **Perbaikan v1.5.0**: Menekan **Next** atau **Previous** tidak lagi mereset urutan acak dan tidak lagi mengulang lagu yang sama dalam satu siklus antrean; pengisian ulang otomatis saat sisa `<= 5` lagu bebas duplikat.

### 5. Lirik Sinkron Per Huruf, Offset Waktu, & Terjemahan Asing
- **Highlight Per Huruf (Grapheme-by-Grapheme)**: Pergerakan warna lirik mengikuti tiap huruf secara mulus (termasuk lirik panjang multi-baris serta aksara Jepang, Mandarin, Korea, dan Latin) dengan ekstrapolasi clock 60fps dan dukungan tag **Enhanced LRC** (`<mm:ss.xx>`).
- **Kontrol Offset Sinkronisasi Lirik**: Tombol **`-` / `Sinkron` / `+`** (`0.25s`) per lagu untuk menyelaraskan file `.lrc` yang sedikit cepat atau lambat.
- **Terjemahan Lirik Bahasa Asing**: Deteksi otomatis aksara asing dengan tombol **Terjemahkan** dan cache offline.

### 6. Sonora Connect: Sinkronisasi, Transfer File Otomatis, & Pemilih 1 Perangkat
- **Sinkronisasi Media Player Lebih Stabil**: State lagu, judul, cover, status putar/jeda, dan posisi waktu selalu sinkron antara perangkat pemutar aktif dan perangkat pengendali (termasuk saat layar mati).
- **Transfer Lagu Otomatis Lintas Perangkat**: Saat lagu belum ada di perangkat tujuan (termasuk judul non-ASCII/Jepang), Sonora otomatis mencoba transfer langsung melalui beberapa jalur IP peer dan mengenali format audio lewat *magic bytes* (`FLAC`, `WAV`, `MP3`, `OGG/Opus`, `M4A`) agar langsung diputar tanpa error.
- **Pemilihan Ketat 1 Perangkat Pemutar**: Daftar perangkat Sonora Connect kini memakai kontrol **radio single-select** (`Perangkat Ini` vs salah satu perangkat terpasang) sehingga hanya **1 perangkat** yang dapat aktif memutar audio dalam satu waktu.

---

## Lokasi Penyimpanan Lagu, Backup & Binari

| Jenis File | Lokasi di Android (File Manager HP) | Lokasi di Windows Desktop (Bebas Diatur ke Drive D/E) |
| :--- | :--- | :--- |
| **Lagu Unduhan & Lirik (`.lrc`)** | **`Internal Storage/Sonora/Music/`** (`/storage/emulated/0/Sonora/Music/`) | `<Folder Data Pilihan>\storage\library\` (default: `%LOCALAPPDATA%\Sonora\storage\library\`) |
| **File Backup (`.sonora-bak`)** | **`Internal Storage/Sonora/Backup/`** (`/storage/emulated/0/Sonora/Backup/`) | `<Folder Data Pilihan>\storage\backups\` |
| **Binari Desktop (`yt-dlp` / `ffmpeg`)** | Tidak dibutuhkan (Pure-Rust Native M4A) | `<Folder Data Pilihan>\bin\` |

> **Mengubah Drive Penyimpanan di Windows Desktop**: Anda bisa langsung memilih drive/folder tujuan (`D:\SonoraData`, `E:\Sonora`, dll.) saat menjalankan installer **`Sonora-Setup-v1.5.0-Windows-x64.exe`**, atau kapan saja dari dalam aplikasi lewat **Pengaturan -> Penyimpanan -> Ubah Lokasi Storage & Bin**.

---

## Spesifikasi Minimum & Rekomendasi

### 1. Android (`arm64-v8a`)

| Komponen | Spesifikasi Minimum | Spesifikasi Rekomendasi |
| :--- | :--- | :--- |
| **Sistem Operasi** | **Android 7.0 (Nougat / API 24)** atau lebih baru | **Android 9.0 (Pie / API 28)** ke atas (mendukung hardware `DynamicsProcessing` 10-Band AutoEQ penuh) |
| **Kompatibilitas Merek / ROM** | **Semua merek Android**: Samsung OneUI, OPPO ColorOS, vivo FuntouchOS/OriginOS, realme UI, Xiaomi MIUI/HyperOS, Asus ZenUI, Infinix XOS, Motorola, Google Pixel / Custom ROM AOSP | Semua ROM Android 9+ (dengan dukungan ekstra metadata *HyperIsland* bila dijalankan di Xiaomi HyperOS) |
| **Prosesor (CPU)** | 64-bit ARM (`arm64-v8a`, Snapdragon seri 400/600 lawas, MediaTek Helio, Exynos, Unisoc) | Octa-core 64-bit `arm64-v8a` |
| **RAM** | **2 GB RAM** (disarankan mengaktifkan *Mode Hemat GPU* di Pengaturan) | **4 GB RAM** atau lebih |
| **Penyimpanan** | **100 MB** ruang kosong untuk aplikasi + ruang penyimpanan sesuai koleksi lagu offline | **1 GB+** ruang kosong untuk koleksi FLAC/M4A offline |

### 2. Windows Desktop (`x64`)

| Komponen | Spesifikasi Minimum | Spesifikasi Rekomendasi |
| :--- | :--- | :--- |
| **Sistem Operasi** | **Windows 10 (64-bit, versi 1903+)** | **Windows 10 / Windows 11 (64-bit)** |
| **Prosesor (CPU)** | Dual-Core 64-bit (`x86_64`, Intel Celeron / Core i3 Gen-4 / AMD Athlon atau setara) | Quad-Core 64-bit (`x86_64`, Intel Core i5 / AMD Ryzen 3 ke atas) |
| **RAM** | **4 GB RAM** (pemakaian RAM aplikasi hanya ~290-320 MB) | **8 GB RAM** atau lebih |
| **Grafis (GPU)** | GPU terintegrasi DirectX 11 (tersedia *Mode Hemat GPU* tanpa blur real-time untuk laptop lawas) | GPU terintegrasi/diskrit DirectX 11+ untuk efek kaca *Liquid Glass* 60-120 FPS |
| **Penyimpanan** | **150 MB** ruang kosong (bebas ditempatkan di Drive C/D/E) | SSD dengan **2 GB+** ruang kosong untuk koleksi Hi-Res Lossless |

---

## Tutorial Lengkap Sonora Connect (Handoff & Remote)

**Sonora Connect** memungkinkan Anda memindahkan pemutaran musik dari HP Android ke PC Windows (atau sebaliknya) pada posisi detik yang sama, serta mengendalikan pemutaran dari jarak jauh tanpa suara ganda (**1 Perangkat Pemutar Aktif**).

### 1. Cara Memasangkan Perangkat Pertama Kali (Wi-Fi LAN / Hotspot)
1. Pastikan **HP Android** dan **PC Windows** berada di jaringan **Wi-Fi yang sama** (atau nyalakan *Hotspot* di HP lalu sambungkan PC ke Hotspot tersebut).
2. Buka **Sonora** di kedua perangkat, lalu ketuk ikon **Perangkat** (di Mini-Player, bar bawah Desktop, atau layar **Now Playing**).
3. **Di Perangkat Penerima (misalnya PC Windows)**: Ketuk **Buat PIN** untuk memunculkan **PIN 6-Digit** (berlaku 60 detik) beserta alamat `IP:Port` lokal.
4. **Di Perangkat Pengirim (misalnya HP Android)**: Ketuk **Cari Perangkat**, ketuk nama PC yang muncul di daftar **Ditemukan di LAN**, masukkan **PIN 6-Digit**, lalu ketuk **Pasangkan**.
5. Setelah terpasang satu kali, kedua perangkat tersimpan permanen di daftar **Perangkat Pemutar**.

### 2. Memilih 1 Perangkat Pemutar Aktif (Handoff) & Remote Kontrol
1. Buka menu **Sonora Connect** -> bagian **Pilih 1 Perangkat Pemutar**.
2. Pilih **Perangkat Ini** untuk memutar lokal, atau pilih salah satu perangkat terpasang untuk memindahkan pemutaran.
3. Hanya **1 perangkat** yang bertanda radio **Aktif**; audio di perangkat pengirim langsung berhenti, lagu ditransfer otomatis bila belum ada di perangkat tujuan, dan perangkat pengirim berubah menjadi **Remote Kontrol** dengan tombol Play/Pause, Next, Previous, dan Seek yang tetap sinkron.

### 3. Menggunakan Sonora Connect Lewat Tailscale (Lintas Jaringan)
Aktifkan **Tailscale** di kedua perangkat, catat IP Tailscale perangkat tujuan (`100.x.y.z`), tekan **Buat PIN** di perangkat tujuan, lalu masukkan IP Tailscale + Port (`41891`) + PIN pada bagian **Pasangkan Perangkat / Peer IP Manual (Tailscale)** di perangkat pengirim.

---

## Kompatibilitas OS Android & HP Low-End

1. **Kompatibilitas Penuh di Semua Merek Android (Non-HyperOS)**: Parameter *HyperIsland* hanyalah metadata tambahan standar Android yang otomatis diabaikan dengan aman di Samsung OneUI, OPPO ColorOS, vivo FuntouchOS, realme UI, Infinix, Asus, Motorola, maupun Pixel/AOSP (tetap menampilkan kontrol MediaStyle & Lockscreen standar Android).
2. **Optimasi Khusus HP Lawas / Low-End**: Audio default berjalan dalam mode **Pure Bypass** (0 beban filter DSP), tersedia toggle **Mode Hemat GPU** di **Pengaturan**, serta pembekuan otomatis seluruh timer/FFT saat layar mati atau aplikasi di latar belakang.

---

## Lisensi & Pengembang

Dikembangkan oleh **Reza Pratama** ([@HillarioRZA](https://github.com/HillarioRZA)).
