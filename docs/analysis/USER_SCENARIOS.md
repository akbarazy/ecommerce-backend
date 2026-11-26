# PRODUCT VARIANT

## A. Skenario Admin

### 1. Membuat Produk Baru beserta Varian Awal (`POST /api/admin/products`)
- **Langkah:** Admin mengirim data produk, kategori, daftar opsi (misal `Size`, `Color`), dan minimal 1 varian awal (SKU, harga, stok, kombinasi opsi).
- **Normal:** Produk, semua opsi, dan varian awal tersimpan dalam satu transaksi (`201 Created`).
- **Error / Ekstrem:**
  - Kategori tidak ditemukan → ditolak (`404 Not Found`).
  - Tanpa opsi, tanpa varian, harga/stok negatif, atau varian tidak mengisi semua opsi → ditolak (`400 Bad Request`).
  - Kombinasi opsi kembar antar varian atau SKU duplikat di payload → ditolak (`400 Bad Request`).
  - SKU sudah dipakai produk/varian lain di sistem → ditolak (`409 Conflict`).
  - Diakses tanpa hak akses admin → ditolak.

### 2. Menambah Varian Susulan (`POST /api/admin/products/{productId}/variants`)
- **Langkah:** Admin memilih produk, lalu mengirim SKU, harga, stok, dan nilai untuk semua opsi milik produk tersebut.
- **Normal:** Varian baru ditambahkan ke produk (`201 Created`).
- **Error / Ekstrem:**
  - Produk tidak ditemukan → ditolak (`404 Not Found`).
  - Ada opsi yang terlewat, tidak terdaftar di produk, atau harga/stok negatif → ditolak (`400 Bad Request`).
  - SKU sudah dipakai atau kombinasi opsi sudah ada di produk yang sama → ditolak (`409 Conflict`).

### 3. Mengubah Varian (`PUT /api/admin/variants/{id}`)
- **Langkah:** Admin memperbarui SKU, harga, stok, berat, gambar, atau kombinasi opsi pada varian tertentu.
- **Normal:** Data varian diperbarui (`200 OK`).
- **Error / Ekstrem:**
  - Varian tidak ditemukan → ditolak (`404 Not Found`).
  - Data wajib tidak lengkap, opsi tidak cocok, atau harga/stok negatif → ditolak (`400 Bad Request`).
  - SKU baru bentrok dengan varian lain atau kombinasi opsi sama dengan varian lain di produk tersebut → ditolak (`409 Conflict`).

### 4. Menghapus Varian (`DELETE /api/admin/variants/{id}`)
- **Langkah:** Admin menghapus satu varian berdasarkan ID.
- **Normal:** Item keranjang (`Cart`) yang merujuk ke varian tersebut dibersihkan otomatis, lalu varian dihapus permanen (`200 OK`).
- **Error / Ekstrem:**
  - Varian tidak ditemukan → ditolak (`404 Not Found`).
  - Varian sudah pernah masuk ke riwayat pesanan (`Order`) → ditolak (`409 Conflict`).
  - Varian adalah satu-satunya varian tersisa pada produk → ditolak (`400 Bad Request`).

## B. Skenario Customer

### 5. Mencari & Melihat Produk Ber-Varian (`GET /api/products/**`)
- **Langkah:** Pengunjung mencari produk (nama, deskripsi, atau SKU varian) dan memfilter kategori/rentang harga, lalu membuka detail produk atau daftar variannya.
- **Normal:** Sistem menampilkan produk lengkap beserta opsi dan daftar variannya (`200 OK`). Jika tidak ada yang cocok, sistem mengembalikan daftar kosong (`200 OK`).
- **Error / Ekstrem:**
  - Produk atau varian yang dibuka tidak ada → ditolak (`404 Not Found`).

### 6. Menambah atau Mengubah Varian di Keranjang *(Login User)* (`POST /api/cart/items`, `PUT /api/cart/items/{itemId}`)
- **Langkah:** Customer memilih `variantId` dan jumlah barang untuk masuk atau diperbarui di keranjang.
- **Normal:** Item keranjang tersimpan; jika varian yang sama sudah ada di keranjang, jumlahnya dijumlahkan (`201 Created` / `200 OK`).
- **Error / Ekstrem:**
  - Varian tidak ditemukan atau item keranjang bukan milik user → ditolak (`404 Not Found`).
  - Stok varian `0` atau total jumlah di keranjang melebihi stok tersedia → ditolak (`400 Bad Request`).

### 7. Checkout Pesanan *(Login User)* (`POST /api/orders/checkout`)
- **Langkah:** Customer melakukan checkout dari isi keranjang dengan menyertakan alamat pengiriman.
- **Normal:** Sistem memvalidasi stok tiap varian, memotong stok secara atomik, menyimpan *snapshot* nama produk, atribut varian (misal `"Size: 42, Color: Black"`), dan harga beli ke pesanan, lalu mengosongkan keranjang (`201 Created`).
- **Error / Ekstrem:**
  - Keranjang kosong → ditolak (`400 Bad Request`).
  - Stok salah satu varian mendadak habis atau kalah cepat oleh transaksi user lain (*race condition*) → seluruh checkout dibatalkan (`400 Bad Request`), stok tidak menjadi minus dan keranjang tetap utuh.

<br>