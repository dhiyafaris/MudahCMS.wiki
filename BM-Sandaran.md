# Sandaran dan pemulihan

Hanya Super Admin boleh melakukannya. Semuanya ada dalam **Sistem & Sandaran**.

## Dua jenis sandaran

| | Isinya | Kegunaan |
| --- | --- | --- |
| Sandaran pangkalan data (`.sqlite`) | Halaman, artikel, produk, pesanan, mesej, pengguna dan tetapan | Membatalkan perubahan yang tersilap |
| Sandaran penuh (`.zip`) | Semua itu, serta gambar, tema dan add-on anda, dan fail `.env` | Berpindah hosting, atau mendapatkan semula laman yang hilang |

## Hidupkan sandaran harian

1. Dalam **Sistem & Sandaran**, cari **Sandaran Tersimpan di Pelayan**.
2. Tandakan **Buat sandaran secara automatik setiap hari (tanpa cron)**.
3. Klik **Simpan Perubahan**.

![Sandaran tersimpan](images/ms/backups.jpg)

Sandaran dibuat apabila seseorang yang log masuk membuka papan pemuka, paling banyak sekali sehari. Jika tiada siapa log masuk hari itu, tiada sandaran untuk hari itu. 7 sandaran harian terakhir dan 10 yang terakhir anda buat sendiri disimpan.

Sebelum perubahan besar, klik **Simpan sandaran sekarang** untuk membuat satu sendiri.

Jika sandaran harian terakhir gagal, **Sistem & Sandaran** akan memberitahu. Biasanya puncanya ruang cakera penuh. Kosongkan sedikit ruang hosting, kemudian klik **Simpan sandaran sekarang**. Salinan yang tidak siap dibuang, jadi ia tidak muncul dalam senarai seperti sandaran yang elok.

Salinan ini berada di pelayan yang sama dengan laman. Jika hosting hilang, sandaran pun hilang, jadi muat turun satu salinan sekali-sekala.

## Muat turun sandaran penuh

1. Dalam **Sistem & Sandaran**, cari **Sandaran penuh**.
2. Taip kata laluan dan klik **Muat turun sandaran penuh**.
3. Simpan fail itu di komputer atau storan awan peribadi.

> Sandaran penuh mengandungi kunci rahsia laman dan maklumat pelanggan anda. Jangan hantar melalui emel atau letak dalam folder yang dikongsi.

Buat sebelum setiap kemas kini, sebelum perubahan besar, dan sekurang-kurangnya sebulan sekali. Untuk kedai yang sibuk, seminggu sekali lebih baik.

## Pulihkan

Pemulihan menggantikan semua kandungan dengan sandaran. Pesanan, mesej dan artikel yang masuk selepas itu akan hilang.

1. Jika laman sibuk, eksport pesanan baharu dahulu. Lihat [Produk dan pesanan](BM-Produk-dan-Pesanan#eksport).
2. Pergi ke **Pulihkan Sandaran**.
3. Pilih sandaran yang tersimpan, atau muat naik fail `.sqlite` sehingga 200 MB. Had muat naik hosting anda mungkin lebih rendah. Jika anda hanya ada sandaran penuh, nyahzip dan guna `database/database.sqlite` di dalamnya.
4. Taip kata laluan dan klik **Pulihkan**.
5. Semua orang dilog keluar. Log masuk dengan kata laluan yang digunakan semasa sandaran itu dibuat.

Salinan keselamatan data semasa disimpan dahulu. Ia disenaraikan sebagai **Sebelum pemulihan**, jadi anda boleh kembali.

Jika sandaran itu tidak dapat dikemas kini kepada versi Mudah CMS anda, laman dikembalikan seperti asal dan satu mesej memberitahu anda. Jika itu pun gagal, mesej itu menyebut salinan keselamatan yang perlu dipulihkan.

Jika hanya satu halaman yang silap, guna [Sejarah versi](BM-Sejarah-Versi).

## Bina semula laman daripada sandaran penuh

Untuk hosting baharu, atau laman yang sudah hilang:

1. Pasang Mudah CMS versi yang sama di hosting baharu. Lihat [Pasang di cPanel](BM-Pasang-di-cPanel). Berhenti sebelum membuka laman dalam pelayar.
2. Dalam File Manager, muat naik ZIP sandaran penuh ke folder laman dan ekstrak di situ. Setuju untuk menggantikan fail.
3. Hidupkan **Show Hidden Files** dan pastikan `.env` ada dan tarikhnya sama dengan sandaran. Kemudian padam ZIP dan `RESTORE.txt`.
4. Jika domain bertukar, buka `.env` dan betulkan `APP_URL`.
5. Buka laman dan log masuk dengan alamat, emel dan kata laluan laman lama.
6. Dalam **Sistem & Sandaran**, klik **Kosongkan Semua Cache**.

Fail `.env` penting. Tanpa kunci yang sama, kata laluan emel dan kod authenticator yang disimpan tidak boleh dibaca.

## Mesej tentang kunci keselamatan berbeza

Mesej ini bermaksud sandaran itu datang dari laman lain, atau dibuat sebelum kunci laman ditukar, dan ada pengguna di dalamnya yang memakai aplikasi authenticator. Memulihkannya akan menyebabkan mereka tidak boleh masuk. Pulihkan juga `.env` yang sepadan, seperti langkah di atas.

## Uji sandaran anda

Sandaran yang tidak pernah diuji mungkin tidak berfungsi. Dua kali setahun, cuba pulihkan satu di [komputer sendiri](BM-Cuba-di-Komputer).
