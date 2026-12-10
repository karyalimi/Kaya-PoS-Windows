# 🛒 Kaya PoS v1.2.0

**Kaya PoS** adalah aplikasi Kasir (*Point of Sale*) desktop sederhana, ringan, dan **portable** untuk Windows. Dibangun menggunakan **C# (WinForms)** dan **SQLite**, aplikasi ini dapat langsung dijalankan tanpa perlu proses instalasi yang rumit—cukup ekstrak dan langsung siap berjualan!

## ✨ Fitur Utama

### 1. 🖥️ Layar Kasir Cepat & Responsif

* **Dukungan Barcode Scanner:** Deteksi otomatis tembakan *scanner* langsung dari kotak pencarian untuk input barang super cepat.

* **Mode Layar Penuh (`F11`):** Menyembunyikan menu navigasi samping agar area transaksi lebih luas dan fokus.

* **Perhitungan Otomatis:** Mendukung diskon nominal (Rp), pajak **PPN 11%** (opsional), dan kalkulasi kembalian otomatis dengan tombol nominal cepat (`20rb`, `50rb`, `100rb`, `Uang Pas`).

* **Multi Metode Pembayaran:** Mendukung pencatatan transaksi **Tunai**, **Transfer**, **QRIS**, dan **Debit/Kredit**.

### 2. 📦 Manajemen Produk & Impor Excel

* **Kelola Kategori & Produk:** Mendukung manajemen stok (dengan batas stok atau tanpa stok), harga modal (untuk kalkulasi profit), kode/barcode unik, serta pratinjau gambar produk.

* **Impor Massal via Excel (`.xlsx`):** Masukkan ratusan produk sekaligus dari file Excel. Dilengkapi dengan fitur **Pratinjau Impor** sebelum disimpan untuk mendeteksi data baru, pembaruan produk lama, maupun baris yang bermasalah.

### 3. 📊 Riwayat Transaksi & Laporan Keuangan

* **Filter Periode Fleksibel:** Pantau transaksi dan grafik penjualan berdasarkan *Hari Ini*, *7 Hari*, *Bulan Ini*, *30 Hari*, atau *Rentang Tanggal Kustom*.

* **Analisis Keuntungan:** Menghitung omzet, jumlah item terjual, rata-rata transaksi, serta laba bersih berdasarkan selisih harga jual dan harga modal.

* **Ekspor Laporan (Excel & PDF):** Ekspor riwayat transaksi lengkap beserta **Rekap Keuntungan per Produk** ke format `.xlsx` atau `.pdf` siap cetak.

* **Pembatalan Transaksi:** Membatalkan transaksi akan secara otomatis mengembalikan stok produk.

### 4. 🧾 Cetak Struk Fleksibel

* **Deteksi Ukuran Kertas Otomatis:** Menyesuaikan format struk secara otomatis untuk printer thermal (**58 mm** / **80 mm**) maupun printer tinta/laser (**A4**).

* **Kustomisasi Toko:** Atur nama toko, logo, alamat, nomor telepon, dan catatan kaki (*footer*) pada struk belanja.

## 💻 Persyaratan Sistem

* **Sistem Operasi:** Windows 7 SP1, 8, 8.1, 10, atau 11 (32-bit / 64-bit).

* **Runtime:** Microsoft .NET Framework 4.0 atau yang lebih baru (4.x).

  > *Catatan: Sebagian besar Windows modern sudah memilikinya. Jika muncul peringatan saat membuka aplikasi, silakan unduh dan pasang [.NET Framework 4.8 Offline Installer](https://dotnet.microsoft.com/download/dotnet-framework/net48).*

## 🚀 Cara Unduh & Menjalankan

Karena bersifat **portable**, tidak ada wizard instalasi sistem yang dibutuhkan. Ikuti langkah mudah berikut:

1. **Unduh (Download ZIP):**
   * Klik tombol hijau **`<> Code`** di bagian kanan atas halaman repositori GitHub ini.
   * Pilih menu **`Download ZIP`** untuk mengunduh seluruh paket aplikasi.

2. **Ekstrak File ZIP:**
   * Klik kanan pada file `.zip` yang sudah diunduh, lalu pilih **Extract All...** (atau gunakan WinRAR/7-Zip) ke folder non-sistem, misalnya:
     ```
     D:\KayaPoS\
     ```
   > ⚠️ **PENTING:** Jangan meletakkan folder aplikasi di dalam `C:\Program Files\` karena Windows membatasi hak akses tulis (*write permission*) di direktori tersebut, yang dapat menghambat penyimpanan database dan gambar.

3. **Jalankan Aplikasi:**
   * Buka folder hasil ekstraksi, lalu **klik dua kali (2x)** pada file **`Kaya PoS.exe`**.

4. **Siap Digunakan!**
   * Saat pertama kali dibuka, akan muncul *Wizard Pengaturan Awal* untuk mengisi nama toko dan logo (opsional). Setelah selesai, aplikasi langsung terbuka dan siap digunakan untuk berjualan.

## 📁 Struktur Direktori Paket

```
KayaPoS/
├── Kaya PoS.exe              # Program utama aplikasi
├── Kaya PoS.exe.config       # Konfigurasi versi .NET
├── System.Data.SQLite.dll    # Pustaka basis data SQLite
├── x86/
│   └── SQLite.Interop.dll    # Komponen SQLite (Windows 32-bit)
├── x64/
│   └── SQLite.Interop.dll    # Komponen SQLite (Windows 64-bit)
├── Contoh-Impor-Produk.xlsx  # Template Excel untuk impor produk massal
├── CARA-PAKAI.txt            # Panduan penggunaan offline
├── KayaPos.db                # (Otomatis dibuat) File basis data utama
└── Images/                   # (Otomatis dibuat) Penyimpanan gambar produk & logo
```

## ⌨️ Pintasan Keyboard (*Shortcuts*)

| Tombol | Fungsi |
| :--- | :--- |
| `F2` | Membuka dialog **Bayar** pada layar kasir |
| `F11` | Masuk / Keluar dari mode **Layar Penuh** |
| `Esc` | Keluar dari mode Layar Penuh / Menutup dialog |
| `Enter` | Menambahkan produk langsung dari kotak pencarian / *Barcode Scanner* |

## 💾 Pencadangan Data (*Backup*)

Seluruh data transaksi, produk, dan pengaturan disimpan secara lokal di dalam file **`KayaPos.db`** serta folder **`Images/`**.

Untuk melakukan *backup* berkala, cukup salin file `KayaPos.db` dan folder `Images/` (atau seluruh folder aplikasi) ke media penyimpanan eksternal seperti Flashdisk atau layanan *cloud* seperti Google Drive.

## 🛠️ Penyelesaian Masalah (*Troubleshooting*)

* **Muncul pesan meminta `.NET Framework` saat dibuka:**
  Pasang [.NET Framework 4.8](https://dotnet.microsoft.com/download/dotnet-framework/net48) dari situs resmi Microsoft.

* **Gagal menyimpan data atau muncul galat database:**
  Pastikan folder aplikasi tidak berada di dalam `C:\Program Files` dan folder memiliki izin baca/tulis (*Read/Write*).

* **Gambar produk tidak tampil:**
  Pastikan format gambar adalah `JPG`, `PNG`, `BMP`, atau `GIF` dan file tidak sedang dikunci/dibuka oleh program lain.

* **Galat teknis lainnya:**
  Periksa file `error.log` yang otomatis terbentuk di dalam folder aplikasi untuk melihat detail catatan kesalahan.

*Dibangun dengan ❤️ menggunakan C# (WinForms) & SQLite.*
