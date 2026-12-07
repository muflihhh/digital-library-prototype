# Digital Library Prototype

> Tugas kelompok mata kuliah Manajemen Proyek. Dibuat oleh Muflichatur Rofiah; pengembangan lanjutan oleh anggota kelompok.

Prototipe sistem peminjaman buku perpustakaan digital, dibuat untuk tugas mata kuliah Manajemen Proyek. Seluruhnya berjalan di browser (HTML, CSS, JavaScript) tanpa backend; data disimpan di `localStorage`.

## Fitur

**Anggota**
- Registrasi dan login
- Jelajah katalog, cari judul atau penulis, filter per kategori
- Pinjam dan kembalikan buku (maksimal 3 buku, denda Rp1.000 per hari keterlambatan)
- Riwayat pinjaman dan notifikasi

**Admin**
- Dashboard ringkasan aktivitas
- Kelola data buku dan anggota (tambah, ubah, hapus)
- Catat peminjaman dan pengembalian
- Laporan buku paling sering dipinjam dan koleksi per kategori

## Menjalankan

Buka `index.html` di browser. Tidak perlu instalasi.

## Akun demo

| Peran | Username | Password |
|-------|----------|----------|
| Anggota | `anggota` | `anggota123` |
| Admin | `admin` | `admin123` |

Akun di atas hanya data contoh untuk keperluan demo. Semua data buku dan anggota pada prototipe ini adalah data fiktif.

## Tampilan

| Beranda | Katalog |
|---------|---------|
| ![Beranda](docs/beranda.png) | ![Katalog](docs/katalog.png) |

| Dashboard anggota | Dashboard admin |
|-------------------|-----------------|
| ![Dashboard anggota](docs/dashboard-anggota.png) | ![Dashboard admin](docs/dashboard-admin.png) |

## Cara pakai

1. Buka `index.html` di browser, atau gunakan demo online di GitHub Pages.
2. Masuk dengan akun demo di bawah, atau daftar akun anggota baru lewat halaman **Sign Up**.
3. **Anggota**: cari buku di Katalog, klik **Pinjam buku**, lalu kembalikan lewat **Buku Pinjaman**. Batas pinjam 3 buku dan denda Rp1.000 per hari keterlambatan.
4. **Admin**: kelola buku dan anggota, catat peminjaman dan pengembalian, lalu lihat laporan.

## Rencana pengembangan

- Menyimpan data di database (saat ini di `localStorage` browser).
- Autentikasi di sisi server dengan password ter-hash.
- Pencarian dan filter yang lebih lengkap.


## Catatan

Ini prototipe untuk simulasi alur, bukan sistem produksi: autentikasi hanya di sisi klien dan password tidak dienkripsi.
