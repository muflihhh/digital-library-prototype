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

## Catatan

Ini prototipe untuk simulasi alur, bukan sistem produksi: autentikasi hanya di sisi klien dan password tidak dienkripsi.
