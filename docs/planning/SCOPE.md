# PRODUCT VARIANT

## Tujuan
Mengubah produk yang tadinya hanya memiliki 1 harga dan 1 stok, menjadi produk yang dapat memiliki banyak variasi (misalnya kombinasi `Size` dan `Color`). Setiap variasi memiliki SKU, harga, stok, berat, dan gambar tersendiri.

## In Scope

1. **Struktur Produk & Varian**
   - Harga dan stok dipindah dari `Product` ke `ProductVariant`.
   - Admin mendefinisikan pilihan opsi di level produk (misalnya `Size`, `Color`), lalu tiap varian mengisi kombinasi nilainya.

2. **Pembuatan Produk (`POST /api/admin/products`)**
   - Saat membuat produk, admin **wajib** langsung mengisi minimal 1 opsi dan minimal 1 varian awal.
   - Setiap varian wajib mengisi semua opsi yang terdaftar pada produk tersebut.
   - SKU harus unik di seluruh sistem, dan kombinasi opsinya tidak boleh kembar dalam satu produk.

3. **Kelola Varian oleh Admin (`/api/admin/.../variants`)**
   - Admin dapat menambah, melihat, mengubah, dan menghapus varian pada produk yang sudah ada.
   - Varian **tidak boleh dihapus** jika:
     - sudah pernah masuk ke pesanan (`Order`), atau
     - merupakan satu-satunya varian tersisa di produk tersebut.
   - Jika varian dihapus, item keranjang (`Cart`) yang menunjuk ke varian tersebut ikut dibersihkan otomatis.

4. **Katalog Publik (`GET /api/products/**`)**
   - Pengunjung dapat melihat detail produk lengkap beserta daftar opsi dan variannya, serta daftar varian per produk maupun detail satu varian.
   - Pencarian produk (`search`) ikut mencocokkan SKU varian, dan filter harga (`minPrice`/`maxPrice`) membaca harga varian.

5. **Keranjang & Checkout**
   - User memasukkan **varian** (bukan produk induk) ke keranjang.
   - Stok varian dicek saat menambahkan/mengubah item di keranjang dan dikurangi saat checkout.
   - Data pesanan (`OrderItem`) menyimpan *snapshot* nama produk, atribut varian (misalnya `"Size: 42, Color: Black"`), dan harga saat dibeli agar riwayat order tidak berubah jika produk diedit di kemudian hari.

## Out of Scope

1. **Edit opsi/varian lewat `PUT /api/admin/products/{id}`:** update produk hanya mengubah nama, deskripsi, dan kategori.
2. **Edit/hapus `ProductOption` setelah produk dibuat:** belum ada endpoint khusus untuk mengubah atau menghapus nama opsi (misalnya menghapus opsi `Color`).
3. **Banyak gambar per varian:** saat ini baru mendukung 1 `imageUrl` per varian.
4. **Banyak kategori per produk:** saat ini 1 produk hanya memiliki 1 kategori.
5. **Filter berdasarkan opsi di API publik:** belum dibuka di endpoint `GET /api/products`.
6. **Status aktif/nonaktif & *soft delete*:** varian yang stoknya `0` masih tampil di katalog (hanya ditolak saat masuk keranjang/checkout), dan hapus varian masih bersifat hapus permanen.
7. **Pengembalian stok saat order dibatalkan & *partial checkout*:** ditangani di fitur terpisah.

<br>