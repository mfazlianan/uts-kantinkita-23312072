# Acceptance Criteria KantinKita

## 1. Issue #5 — Kasir dapat mencatat transaksi
- **Given:** Kasir sudah masuk ke sistem dan berada di halaman kasir.
- **When:** Kasir memilih satu atau lebih menu, menentukan jumlah, dan menekan tombol simpan transaksi.
- **Then:** Transaksi tersimpan di basis data, stok menu berkurang sesuai jumlah pembelian, dan bukti transaksi ditampilkan.

## 2. Issue #11 — Mahasiswa dapat melihat status pesanan
- **Given:** Mahasiswa telah berhasil membuat pesanan preorder.
- **When:** Mahasiswa membuka halaman riwayat atau detail pesanan.
- **Then:** Sistem menampilkan status terkini pesanan (`Menunggu`, `Diproses`, `Siap Diambil`, atau `Selesai`) sesuai pembaruan dari kasir.

## 3. Issue #15 — Menu habis tidak dapat dipesan
- **Given:** Pemilik stan mengatur stok suatu menu menjadi `0` atau stok habis terjual.
- **When:** Mahasiswa atau kasir melihat daftar menu.
- **Then:** Menu tersebut ditandai dengan status `Habis` dan tombol tambah ke keranjang dinonaktifkan.  