# Bina kedai online

Pelanggan memasukkan barang ke dalam troli dan menempah melalui WhatsApp, atau bayar dengan DuitNow QR atau pindahan bank. Tiada bayaran kad, jadi anda sendiri yang mengesahkan setiap bayaran.

![Senarai produk](images/ms/site-catalogue.jpg)

## 1. Hidupkan kedai

Dalam **Tetapan Laman**, di bawah **Modul Laman Web Aktif**, tandakan **Kedai Online (Produk & Pesanan)** dan simpan. Untuk laman baharu, modul ini memang sudah aktif.

## 2. Tetapkan bayaran

Dalam **Tetapan Laman**, cari **Tetapan E-Commerce Basic & Checkout**.

![Tetapan kedai](images/ms/settings-shop.jpg)

1. **Simbol Mata Wang** bermula dengan RM.
2. Tandakan **Aktifkan Checkout Pesanan WhatsApp** untuk menerima pesanan melalui WhatsApp. Nombornya diambil dari **Hubungi & WhatsApp**, jadi isi di situ dahulu.
3. Tandakan **Aktifkan Checkout DuitNow QR / Pindahan Bank Manual** untuk menerima pindahan. Isi nama bank, nombor akaun dan nama pemegang akaun. Gambar DuitNow QR pun boleh dimuat naik.
4. **Stok rendah pada** ialah bilangan stok sebelum produk ditanda Stok Terhad. Nilai asalnya 3.
5. **Batalkan Pesanan Belum Dibayar Selepas (Jam)** memulangkan stok jika tiada bayaran. Nilai asalnya 48. Taip 0 jika tidak mahu ada pembatalan.
6. Simpan.

Semak nombor akaun dua kali. Jika tiada nombor WhatsApp dan tiada maklumat bank, kedai berhenti menerima pesanan.

Membuang tanda pada kedua-dua kotak tidak menutup kedai selagi nombor WhatsApp masih ada. Untuk menutupnya, matikan modulnya.

## 3. Tambah produk

1. Buka **Produk** dan klik **Tambah Produk**.
2. Isi nama, kategori dan harga.
3. Untuk memaparkan harga lama yang dipotong, isi **Harga Asal / Coretan (Pilihan)**.
4. Tambah foto. Guna bentuk yang sama untuk semua produk supaya senarai nampak kemas.
5. Isi **Kuantiti Stok (Pilihan)** jika mahu kedai mengira stok. Biarkan kosong jika barang dibuat mengikut tempahan.
6. Biarkan **Aktif** ditandakan dan klik **Cipta**.

![Menambah produk](images/ms/product-form.jpg)

## 4. Letak kedai pada halaman

Muatkan susunan **E-Commerce Basic (Kedai Online)** dalam [Pembina Halaman](BM-Pembina-Halaman), atau tambah seksyen **Kedai Produk** pada mana-mana halaman. Tandakan **Papar Penapis Kategori** jika anda menjual beberapa jenis barang.

Susunan ini menambah empat produk contoh jika anda belum ada produk. Produk itu ditambah apabila anda menyimpan halaman sebagai **Aktif**, dan pelawat boleh melihatnya, jadi tambah produk sendiri dahulu atau padam yang contoh.

Seksyen ini memaparkan 60 produk pada satu masa. Jika ada lebih, pelanggan klik **Muat lagi**.

Tema **Storefront** dibuat untuk kedai kecil dan kafe, dengan butang tempah yang sentiasa mudah dicapai.

![Tema Storefront](images/ms/theme-storefront.jpg)

## 5. Buat pesanan ujian

Log keluar, masukkan sesuatu ke dalam troli dan tempah dengan setiap cara bayaran yang anda hidupkan.

![Troli](images/ms/cart.jpg)

Apa yang pelanggan nampak:

1. Mereka mengisi nama dan nombor telefon, serta alamat jika ada penghantaran.
2. Dengan WhatsApp, mesej berisi pesanan terbuka, sedia untuk dihantar kepada anda.
3. Dengan DuitNow atau pindahan bank, mereka nampak QR dan maklumat akaun anda.
4. Mereka juga dapat pautan peribadi untuk menyemak perkembangan pesanan.

![Halaman pesanan yang dilihat pelanggan](images/ms/order-status.jpg)

Troli kekal berisi jika pelanggan memuat semula atau membuka halaman lain dalam tab yang sama. Hanya produk yang disimpan. Nama dan nombor telefon mereka tidak disimpan dalam pelayar.

Kemudian buka **Pesanan**, pastikan ia masuk, dan padam.

## 6. Dapat makluman pesanan baharu

Hidupkan notifikasi emel atau Telegram dalam [Tetapan dan notifikasi](BM-Tetapan-dan-Notifikasi), dan tandakan **Pesanan Kedai baharu**.

## Setiap hari

1. Buka **Pesanan** dan semak bayaran dalam aplikasi bank anda.
2. Tukar bayaran kepada **Telah dibayar** apabila duit sudah masuk.
3. Tukar pesanan kepada **Disahkan**, kemudian **Selesai** apabila sudah dihantar.

[Produk dan pesanan](BM-Produk-dan-Pesanan) menerangkan setiap status dan cara stok dikira.

## Sebelum dibuka

- Buat halaman untuk syarat penghantaran, bayaran balik dan privasi, dan pautkan di [footer](BM-Warna-Fon-Header-Footer#footer).
- Nyatakan kos penghantaran. Kedai tidak menambah kos itu pada jumlah.
