# Pasang di cPanel

Anda perlukan akaun cPanel dan domain yang sudah dihalakan ke hosting itu. Pangkalan data dan terminal tidak diperlukan.

## 1. Semak PHP

1. Dalam cPanel, buka **Select PHP Version** (sesetengah hosting menamakannya **MultiPHP Manager**).
2. Pilih PHP 8.3 atau lebih baharu.
3. Di bahagian Extensions, pastikan ini ditandakan: `pdo_sqlite`, `sqlite3`, `gd`, `fileinfo`, `mbstring`, `xml`, `openssl` dan `zip`.
4. Buka **SSL/TLS Status** dan pastikan domain anda ada sijil, supaya laman dibuka dengan `https://`.

## 2. Muat turun fail yang betul

1. Pergi ke [Releases](https://github.com/dhiyafaris/MudahCMS/releases).
2. Pada versi paling baharu, muat turun `mudah-cms-1.1.8.zip` (nombornya berubah mengikut versi).

> Jangan guna butang hijau **Code** di GitHub. Fail itu tidak lengkap dan laman tidak akan berfungsi.

Fail yang berakhir dengan `-upgrade.zip` hanya untuk laman yang sudah menggunakan Mudah CMS.

## 3. Muat naik

1. Dalam cPanel, buka **File Manager** dan masuk ke `public_html`. Untuk subdomain atau addon domain, masuk ke folder domain itu.
2. Jika ada fail contoh `index.html`, padam.
3. Klik **Upload** dan pilih fail ZIP.
4. Klik kanan pada ZIP dan pilih **Extract**.
5. Pastikan `app`, `public` dan folder lain berada terus di dalam `public_html`, kemudian padam ZIP.

## 4. Isi borang pemasangan

Buka domain anda dalam pelayar. Borang pemasangan akan muncul sendiri.

![Borang pemasangan](images/ms/install.jpg)

1. Pilih Bahasa Melayu atau English.
2. **1. Pilih Konsep Laman Web Anda**: pilih yang paling hampir. Pilihan ini menentukan seksyen permulaan di laman utama. Semuanya boleh diubah kemudian.
3. **2. Maklumat Asas Laman Web**: taip nama laman. Pastikan **Alamat Laman Web** ialah domain sebenar anda, kerana emel dan pautan menggunakannya. Masukkan nombor WhatsApp dengan kod negara tanpa tanda tambah, contohnya `60123456789`. **E-mel Perhubungan** dipaparkan kepada pelawat, jadi biarkan kosong jika tidak mahu ada emel di laman.
4. **3. Akaun Super Admin**: taip nama, emel dan kata laluan. Kata laluan perlu sekurang-kurangnya 8 aksara, ada huruf dan nombor.
5. Biarkan **Muatkan kandungan contoh supaya laman web terus kelihatan kemas** ditandakan jika anda mahu contoh untuk disunting. Buang tanda jika mahu mula kosong.
6. Klik **Selesaikan Pemasangan & Lancarkan Web**.

![Membuat akaun anda](images/ms/install-account.jpg)

Anda terus log masuk. Halaman pemasangan mengunci dirinya sendiri, jadi orang lain tidak boleh menjalankannya.

## 5. Pastikan fail peribadi disekat

Buka dua alamat ini dengan domain anda. Kedua-duanya mesti memaparkan 403 Forbidden:

- `https://domainanda.com/.env`
- `https://domainanda.com/database/database.sqlite`

Jika mana-mana satu terbuka atau dimuat turun, tutup laman dahulu dan tanya hosting sama ada fail `.htaccess` dibenarkan. Fail tersebut menyimpan kunci rahsia dan semua data anda.

## Jika borang pemasangan tidak muncul

| Apa yang anda nampak | Apa perlu dibuat |
| --- | --- |
| "Pelayan ini kekurangan sesuatu yang diperlukan oleh Mudah CMS" | Halaman itu menyenaraikan apa yang kurang. Jika ia menyebut sambungan PHP, tandakannya dalam **Select PHP Version**. Jika ia menyebut folder, tetapkan folder itu kepada 755 dalam File Manager. Kemudian muat semula. |
| "Persediaan memerlukan satu langkah lagi" | Dalam File Manager, tetapkan kebenaran `.env` kepada 644 atau 664, kemudian muat semula. |
| `Failed to open required 'vendor/autoload.php'` | Anda memuat turun kod sumber. Guna ZIP dari Releases. |
| Ralat 500 | Pastikan PHP 8.3 atau lebih baharu, kemudian lihat [Penyelesaian masalah](BM-Penyelesaian-Masalah). |
| "readonly database" | Tetapkan folder `database` kepada 755 dan `database/database.sqlite` kepada 644 atau 664. |

Untuk melihat fail yang bermula dengan titik seperti `.env`, buka **Settings** dalam File Manager dan tandakan **Show Hidden Files**.

Seterusnya: [Bina laman dari mula](BM-Bina-Laman-dari-Mula)
