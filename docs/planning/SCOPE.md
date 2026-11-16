# Scope Fitur Product Variant

> **Catatan Dokumentasi:** Dokumen ini disusun secara retrospektif untuk merapikan dokumentasi perencanaan berdasarkan implementasi fitur **Product Variant** yang telah berjalan pada repository ini.

## 1. Latar Belakang & Tujuan

Mengubah struktur katalog dari model produk tunggal (`price` dan `stock` langsung di entitas `Product`) menjadi model produk berbasis **opsi dinamis** (`ProductOption`) dan **varian SKU** (`ProductVariant`). Dengan model ini, satu `Product` dapat memiliki banyak variasi (misalnya kombinasi `Size` dan `Color`) yang masing-masing memiliki SKU, harga, stok, berat, dan gambar tersendiri serta terintegrasi ke alur keranjang (`CartItem`) dan pemesanan (`OrderItem`).

---

## 2. In-Scope (Cakupan Fitur yang Diimplementasikan)

### 2.1 Struktur Data & Relasi Entitas
- **`Product`**:
  - Menghapus kolom `price` dan `stock` dari level produk induk.
  - Memiliki relasi `OneToMany` ke `ProductOption` dan `ProductVariant` (`CascadeType.ALL`, `orphanRemoval = true`), serta `ManyToOne` ke satu `Category`.
- **`ProductOption`**:
  - Mendefinisikan nama dimensi opsi dinamis per produk (misalnya `Size`, `Color`) dengan panjang maksimal 100 karakter.
  - Unik per pasangan `(product_id, name)`.
- **`ProductVariant`**:
  - Unit SKU yang dapat dibeli pengguna, memiliki field:
    - `sku` (wajib, unik secara global di seluruh sistem, maksimal 100 karakter),
    - `price` (`BigDecimal(12,2)`, wajib, `>= 0`),
    - `stock` (`Integer`, wajib pada request, default `0`, `>= 0`),
    - `weight` (`BigDecimal(10,2)`, opsional, `>= 0`),
    - `imageUrl` (`String`, opsional, maksimal 500 karakter).
- **`VariantOption`**:
  - Memetakan nilai opsi untuk setiap varian dengan menghubungkan `ProductVariant` dan `ProductOption`.
  - Unik per pasangan `(variant_id, option_id)`, dengan `value` wajib dan maksimal 100 karakter.

### 2.2 Pembuatan Produk beserta Varian Awal (`POST /api/admin/products`)
- Pembuatan produk dilakukan secara transaksional (`@Transactional`) mencakup `Product`, daftar `ProductOption`, dan daftar `ProductVariant` awal.
- **Batasan & Validasi**:
  - Produk wajib memiliki minimal **1 `ProductOption`** (nama opsi tidak boleh kosong/duplikat, setiap opsi wajib memiliki minimal 1 nilai tidak kosong dan tanpa duplikat).
  - Produk wajib memiliki minimal **1 `ProductVariant`** awal.
  - Setiap varian wajib mendefinisikan nilai untuk **seluruh** `ProductOption` yang didaftarkan pada produk tersebut (tidak boleh ada opsi yang terlewat, duplikat, atau menggunakan nama/nilai opsi yang tidak terdaftar).
  - Tidak boleh ada SKU duplikat (baik di dalam payload request maupun terhadap database) serta tidak boleh ada kombinasi nilai opsi yang duplikat antar varian (pengecekan *case-insensitive*).

### 2.3 Manajemen Varian oleh Admin (`/api/admin/**`, Akses `ROLE_ADMIN`)
- `POST /api/admin/products/{productId}/variants`: Menambahkan varian susulan ke produk yang sudah ada.
  - Identifikasi opsi pada `VariantOptionRequest` mendukung `optionId` atau `optionName`.
  - Wajib mengisi seluruh `ProductOption` yang dimiliki produk; kombinasi nilai opsi tidak boleh sama dengan varian yang sudah ada; SKU harus unik.
- `GET /api/admin/products/{productId}/variants`: Mengambil semua varian milik suatu produk.
- `GET /api/admin/variants/{id}`: Mengambil detail satu varian berdasarkan ID.
- `PUT /api/admin/variants/{id}`: Memperbarui `sku` (tetap unik), `price`, `stock`, `weight`, `imageUrl`, dan kombinasi `variantOptions` (wajib memenuhi seluruh opsi produk jika produk memiliki opsi).
- `DELETE /api/admin/variants/{id}`: Menghapus varian dengan aturan pengaman:
  - Ditolak (`409 Conflict`) jika varian sudah pernah direferensikan oleh `OrderItem`.
  - Ditolak (`400 Bad Request`) jika varian tersebut merupakan satu-satunya/varian terakhir pada produk.
  - Menghapus `CartItem` yang merujuk ke varian terkait sebelum varian dihapus.

### 2.4 Katalog Produk & Varian Publik (`/api/products/**`, Tanpa Autentikasi)
- `GET /api/products`: Pencarian dan filter katalog produk mendukung `search` (mencocokkan `Product.name`, `Product.description`, dan `ProductVariant.sku`), `categoryId`, `minPrice`, `maxPrice` (melalui `LEFT JOIN` ke `ProductVariant` dengan `DISTINCT`), serta pagination dan sorting (`Pageable`).
- `GET /api/products/{id}`: Detail produk beserta daftar `options` dan `variants`.
- `GET /api/products/{id}/variants`: Daftar varian milik produk tertentu.
- `GET /api/products/variants/{variantId}`: Detail satu varian.

### 2.5 Integrasi Keranjang & Checkout
- **Shopping Cart (`CartItem`)**:
  - Item keranjang berelasi langsung ke `ProductVariant` (`variant_id`, unik per pasangan `user_id` dan `variant_id`).
  - Penambahan dan pembaruan kuantitas item keranjang memvalidasi ketersediaan stok pada `ProductVariant`.
- **Checkout & Order (`OrderItem`)**:
  - Checkout memvalidasi stok masing-masing `ProductVariant` dan melakukan pengurangan stok secara atomik via query (`UPDATE ProductVariant pv SET pv.stock = pv.stock - :quantity WHERE pv.id = :id AND pv.stock >= :quantity`).
  - `OrderItem` menyimpan referensi ke `ProductVariant` beserta snapshot `productName`, `variantAttributes` (format `"OptionName: Value, ..."`), dan `priceAtPurchase` agar riwayat pesanan tetap konsisten meskipun harga/atribut varian berubah di kemudian hari.

---

## 3. Out-of-Scope (Batasan di Luar Cakupan Fitur Ini)

Hal-hal berikut **tidak termasuk** dalam cakupan implementasi fitur Product Variant saat ini dan dicatat sebagai batasan sistem atau rencana terpisah:

1. **Modifikasi Opsi & Varian melalui Update Produk (`PUT /api/admin/products/{id}`)**:
   - Endpoint update produk hanya mengubah `name`, `description`, dan `category`; tidak mendukung penambahan, perubahan, atau penghapusan `ProductOption` maupun `ProductVariant`.
2. **Endpoint Khusus Manajemen `ProductOption` & Aturan Stok `0` saat Hapus Opsi**:
   - Tidak tersedia endpoint terpisah untuk membuat, mengubah, menonaktifkan, atau menghapus `ProductOption` maupun nilai opsinya (termasuk validasi stok harus `0` sebelum opsi/nilai opsi dihapus atau dinonaktifkan).
3. **Banyak Gambar per Varian (*Multiple Images per Variant*)**:
   - `ProductVariant` saat ini hanya mendukung satu field `imageUrl`, belum mendukung galeri atau daftar banyak gambar per varian.
4. **Banyak Kategori per Produk (*Multi-Category*)**:
   - Satu `Product` tetap hanya memiliki satu `Category` (`ManyToOne`); dukungan multi-kategori ditangani pada perencanaan terpisah (`docs/planning/multi-category`).
5. **Filter Atribut Varian pada REST API Publik**:
   - Meskipun `ProductSpecification` memiliki helper `hasAttribute`/`hasAttributes` untuk filter berdasarkan pasangan nama-nilai opsi, parameter filter atribut tersebut belum diekspos pada endpoint `GET /api/products`.
6. **Soft Delete / Status Aktif-Nonaktif Produk & Varian**:
   - Tidak ada mekanisme *soft delete* (`deletedAt`) atau flag `isActive`; penghapusan varian bersifat permanen (*hard delete*) selama belum terkait order dan bukan varian terakhir.
7. **Pengembalian Stok Otomatis saat Pembatalan Order & Fitur Checkout Lanjutan**:
   - Restorasi stok varian saat status order berubah menjadi `CANCELLED`, reservasi stok di keranjang, harga promo/diskon per varian, serta *partial checkout* berada di luar cakupan fitur ini.
