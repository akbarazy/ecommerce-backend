# PRODUCT VARIANT

## 1. Aturan Opsi Produk (`ProductOption`)
- **Jumlah jenis opsi per produk:** Minimal **1** (misal `Size`), maksimal **tidak dibatasi**.
- **Jumlah nilai per opsi:** Minimal **1** (misal `40`, `41`), maksimal **tidak dibatasi**.
- **Nama opsi:** Wajib unik dalam satu produk (*case-insensitive*), tidak boleh kosong, maksimal **100 karakter**.
- **Nilai opsi:** Tidak boleh kosong, unik dalam satu opsi (*case-insensitive* saat buat produk), maksimal **100 karakter**.

## 2. Aturan Varian Produk (`ProductVariant`)
- **Jumlah varian per produk:** Minimal **1** (saat produk dibuat maupun setelah dihapus), maksimal **tidak dibatasi**.
- **Kelengkapan opsi:** Setiap varian **wajib mengisi semua** jenis opsi yang dimiliki produk tersebut (tepat 1 nilai per opsi, tidak boleh ada yang terlewat atau ganda).
- **Keunikan kombinasi:** Dalam satu produk, tidak boleh ada dua varian dengan kombinasi nilai opsi yang sama (*case-insensitive*).
- **SKU:** Wajib diisi, maksimal **100 karakter**, dan **wajib unik secara global** di seluruh sistem.
- **Harga:** Wajib diisi, minimal **0** (tidak boleh negatif).
- **Stok:** Wajib diisi pada input, minimal **0** (tidak boleh negatif).
- **Berat:** Opsional; jika diisi, minimal **0**.
- **Gambar:** Opsional; maksimal **1 URL gambar** per varian, panjang maksimal **500 karakter**.

## 3. Aturan Perubahan & Penghapusan Varian
- **Tambah/ubah varian susulan:** Boleh menggunakan nilai opsi baru untuk jenis opsi yang sudah ada pada produk, selama kombinasi nilai opsinya tidak bentrok dengan varian lain.
- **Update produk induk:** Tidak mengubah opsi maupun varian (hanya mengubah nama, deskripsi, dan kategori).
- **Larangan hapus varian:** Varian **tidak boleh dihapus** jika:
  1. Sudah pernah masuk ke riwayat pesanan (`Order`), **atau**
  2. Merupakan **satu-satunya varian tersisa** pada produk tersebut.
- **Efek samping hapus varian:** Jika diizinkan hapus, semua item keranjang (`Cart`) yang menunjuk ke varian tersebut ikut terhapus otomatis.

## 4. Aturan Keranjang & Checkout
- **Kuantitas keranjang:** Minimal **1** per item, dan total jumlahnya **tidak boleh melebihi stok varian** yang tersedia (varian stok `0` tidak bisa dimasukkan ke keranjang).
- **Duplikasi di keranjang:** Satu user hanya memiliki 1 baris per varian di keranjang; menambah varian yang sama akan **menjumlahkan** kuantitasnya.
- **Validasi stok saat checkout:** Stok varian divalidasi ulang dan dikurangi secara atomik agar stok **tidak pernah minus**, termasuk saat terjadi transaksi bersamaan.
- **Snapshot pesanan:** Item pesanan menyimpan salinan **nama produk**, **atribut varian** (misal `"Size: 42, Color: Black"`), dan **harga saat dibeli** agar riwayat order tidak berubah jika produk/varian diedit di masa depan.
- **Pengosongan keranjang:** Setelah checkout berhasil, seluruh isi keranjang user langsung dikosongkan.

<br>