# Produk dan pesanan

Baru mula berniaga di sini? Baca [Bina kedai online](BM-Kedai-Online) dahulu.

## Produk

![Senarai produk](images/ms/products.jpg)

| Medan | Nota |
| --- | --- |
| **Nama Produk** | |
| **Kategori** | Pelanggan boleh menapis mengikutnya. Eja dengan cara yang sama setiap kali. |
| **Harga** | |
| **Harga Asal / Coretan (Pilihan)** | Dipaparkan dengan garis potong di sebelah harga |
| **Ringkasan Pendek** | Satu baris pada kad produk |
| **Penerangan Penuh** | Tidak dipaparkan oleh tema terbina. Letak apa yang pelanggan perlu tahu dalam ringkasan. |
| **Status Stok** | **Ada Stok**, **Stok Terhad** atau **Habis Stok** |
| **Kuantiti Stok (Pilihan)** | Isi nombor jika mahu kedai mengira untuk anda |
| **Aktif** | Buang tanda untuk menyembunyikan produk tanpa memadamnya |
| **Pilihan (tema boleh menonjolkannya)** | Tema terbina tidak menggunakannya. Tema tersuai boleh. |

Tiada pilihan saiz atau warna. Tambah setiap satu sebagai produk sendiri, contohnya "Baju batik, M" dan "Baju batik, L".

## Cara stok dikira

Ini hanya untuk produk yang ada kuantiti stok.

- Apabila pesanan dibuat, barang terus ditolak daripada stok.
- Apabila bilangan mencapai nombor **Stok rendah pada**, produk ditanda **Stok Terhad** dan anda dimaklumkan, jika notifikasi hidup.
- Pada sifar, produk memaparkan **Habis Stok** dan tidak boleh ditempah.
- Membatalkan pesanan memulangkan barang ke stok. Membukanya semula akan menolaknya sekali lagi, atau sebanyak yang masih ada.

Apabila menambah stok produk yang sudah habis, taip bilangan baharu dan simpan. Produk itu boleh ditempah semula. Produk yang anda sendiri tandakan **Habis Stok** semasa stoknya masih ada kekal begitu sehingga anda mengubahnya.

Jika pesanan masuk semasa anda menyunting produk, menyimpannya tidak mengembalikan stok yang sudah dijual, kecuali anda sendiri mengubah kuantitinya.

## Pesanan

![Pesanan](images/ms/orders.jpg)

Setiap pesanan ada dua status. Ubah salah satu dan klik **Kemas Kini**.

**Bayaran**

| Status | Maksud |
| --- | --- |
| **Belum dibayar** | Pesanan WhatsApp baharu |
| **Bayaran sedang disemak** | Pesanan DuitNow atau bank baharu. Semak aplikasi bank anda. |
| **Telah dibayar** | Duit sudah masuk |
| **Bayaran gagal** | Bayaran tidak berjaya |
| **Dipulangkan** | Anda sudah memulangkan duit |

**Pesanan**

| Status | Maksud |
| --- | --- |
| **Diterima** | Baru masuk |
| **Disahkan** | Anda sudah menerimanya |
| **Selesai** | Sudah dihantar atau diambil |
| **Dibatalkan** | Tidak diteruskan. Stok dipulangkan. |

Menukar status di sini tidak memindahkan duit. Bayaran balik dibuat dari bank anda sendiri.

> Jangan bergantung pada tangkapan skrin resit. Pastikan duit memang ada dalam akaun bank sebelum menukar pesanan kepada **Telah dibayar**.

## Pesanan yang belum dibayar

Pesanan yang masih baharu dan belum dibayar dibatalkan selepas 48 jam, dan stoknya dijual semula. Pesanan yang bayarannya sedang disemak diberi masa tiga kali lebih lama. Sahkan pesanan atau tandakan sudah dibayar untuk mengekalkannya.

Super Admin atau klien boleh menukar bilangan jam dalam **Tetapan Laman**, di bawah **Batalkan Pesanan Belum Dibayar Selepas (Jam)**. Taip 0 untuk mematikannya.

## Apa yang pelanggan dapat

- Halaman peribadi yang memaparkan pesanan dan statusnya. Pautan sah selama 90 hari.
- Resit melalui emel, jika mereka memberi alamat emel dan laman boleh menghantar emel.
- Untuk pesanan WhatsApp, mesej siap ditulis untuk dihantar kepada anda.

Jika pelanggan klik butang tempah dua kali, atau mencuba lagi selepas sambungan terputus, anda tetap menerima satu pesanan sahaja.

## Padam pesanan

Memadam pesanan terbuka yang belum dibayar memulangkan stoknya. Memadam pesanan yang sudah dibayar atau selesai tidak. Untuk rekod anda, lebih baik tukar kepada **Dibatalkan** daripada memadam.

## Eksport

Klik **Eksport CSV** untuk memuat turun pesanan ke Excel atau Google Sheets. Fail itu mengandungi nama, nombor telefon dan alamat, jadi simpan dengan cermat.

## Jika kedai tertutup

Satu notis dalam panel admin memberitahu apabila pelanggan tidak boleh menempah. Maksudnya tiada cara bayaran yang sedia: tambah nombor WhatsApp, atau tandakan kotak pindahan bank dan isi nombor akaun, dalam **Tetapan Laman**.

## Had

- 50 produk berbeza bagi setiap pesanan, dan 99 unit setiap satu
- 5 pesanan seminit dan 20 sejam dari sambungan yang sama, untuk menghalang spam
- 10 pesanan belum dibayar dalam masa dua jam daripada pelawat yang sama
