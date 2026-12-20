# Lab8Web — PHP dan Database MySQL

## Deskripsi Praktikum
Aplikasi CRUD sederhana berbasis PHP dan MySQL/MariaDB dengan studi kasus pengelolaan **Data Barang** (`data_barang`) pada database `latihan1`.

## Langkah-Langkah & Hasil Pengujian
1. **Persiapan XAMPP & phpMyAdmin**: Menjalankan modul Apache dan MySQL, membuat database `latihan1`, tabel `data_barang`, serta data awal.
2. **Koneksi Database (`koneksi.php`)**: Menghubungkan PHP ke MySQL menggunakan `mysqli_connect`.
3. **Read (`index.php`)**: Menampilkan seluruh data barang dari tabel `data_barang` beserta tombol ubah dan hapus.
4. **Create (`tambah.php`)**: Menambahkan data barang baru dan mengunggah file gambar ke folder `gambar/`.
5. **Update (`ubah.php`)**: Memperbarui data barang berdasarkan `id_barang`.
6. **Delete (`hapus.php`)**: Menghapus data barang berdasarkan `id_barang`.

## Screenshot
`koneksi.php`

`index.php`
![alt text](gambar/index.png)
`tambah.php`
![alt text](gambar/Tambah.png)
`ubah.php`
![alt text](gambar/Ubah.png)

```[cite: 14, 15, 17, 18, 20, 22]
