# PRODUCT VARIANT

## Fase 1 — Fondasi Data & Snapshot Transaksi
- Pindahkan harga dan stok dari `Product` ke `ProductVariant`, tambah `ProductOption` & `VariantOption`, serta alihkan `CartItem` dan `OrderItem` ke varian (lengkap dengan *snapshot* harga dan atribut di `OrderItem`).
- **Kenapa duluan:** Jika kolom `price`/`stock` di `Product` dihapus sebelum relasi keranjang, order, dan *snapshot* siap, alur transaksi langsung error.

## Fase 2 — Input Produk Ber-Varian (Admin)
- Ubah `POST /api/admin/products` agar wajib mengisi opsi dan minimal 1 varian awal yang valid.
- **Kenapa di sini:** Menjamin setiap produk baru selalu punya minimal 1 varian sebelum katalog dan keranjang mulai membacanya.

## Fase 3 — Kelola Varian Susulan & Pengaman Data
- Sediakan fitur tambah, ubah, dan hapus varian pada produk yang sudah ada, dengan aturan tolak hapus jika varian sudah masuk `Order` atau merupakan varian terakhir (serta bersihkan `Cart` terkait).
- **Kenapa di sini:** Admin harus bisa mengelola stok dan varian dengan aman tanpa meninggalkan produk kosong atau merusak riwayat order.

## Fase 4 — Katalog & Pencarian Publik
- Buka endpoint katalog publik (`GET /api/products/**`) lengkap dengan opsi, varian, pencarian SKU, dan filter harga berbasis varian.
- **Kenapa di sini:** Tampilan publik baru aman dibuka setelah data varian pasti tersedia dan aman dikelola.

## Fase 5 — Keranjang, Checkout Atomik & Hak Akses
- Hubungkan keranjang dan checkout ke `variantId`, cek stok sebelum masuk keranjang, potong stok secara atomik saat checkout, serta kunci akses admin dan publik.
- **Kenapa di sini:** Alur stok dan checkout paling rawan *bug*; baru aman diaktifkan setelah katalog siap dan pemotongan stok dijamin tidak minus.

## Fase 6 — Verifikasi Alur Penuh
- Uji alur utuh dari buat produk ber-varian → kelola varian → masuk keranjang → checkout.
- **Kenapa di sini:** Memastikan fondasi benar-benar stabil sebelum fitur tambahan dibangun di atasnya.

## Fase 7 — Penyempurnaan Varian & Katalog
- Varian stok `0` dianggap nonaktif, dukung banyak gambar per varian, banyak kategori per produk, filter opsi di API publik, dan kembalikan stok saat order dibatalkan.
- **Kenapa di sini:** Semua fitur ini bergantung pada struktur varian yang sudah stabil agar risiko *bug* tidak menumpuk saat migrasi awal.

## Fase 8 — *Partial Checkout*
- Dukung checkout untuk sebagian item yang dipilih di keranjang (tidak harus semua).
- **Kenapa paling akhir:** Bergantung penuh pada kestabilan keranjang berbasis varian dan pemotongan stok atomik per item di Fase 5.

<br>