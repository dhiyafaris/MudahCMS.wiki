# Cuba di komputer sendiri

Cara ini sesuai untuk belajar atau membina laman sebelum membayar hosting. Anda perlu guna terminal, tetapi hanya untuk beberapa arahan.

## Apa yang perlu dipasang dahulu

- PHP 8.3 atau lebih baharu, dengan sambungan yang disenaraikan dalam [Pasang di cPanel](BM-Pasang-di-cPanel#1-semak-php)
- [Composer](https://getcomposer.org/)
- [Git](https://git-scm.com/)

Di Windows, [Laravel Herd](https://herd.laravel.com/) memasang PHP dan Composer sekali gus. Di Mac, anda boleh guna Herd atau Homebrew.

## Mulakan

Jalankan satu persatu:

```bash
git clone https://github.com/dhiyafaris/MudahCMS.git
cd MudahCMS
composer run mudah:install
php artisan serve
```

Buka `http://127.0.0.1:8000` dalam pelayar. Panel admin berada di `http://127.0.0.1:8000/admin`.

## Log masuk

Pemasangan di komputer membuat dua akaun latihan, supaya anda boleh lihat kedua-dua sudut:

| Akaun | Emel | Kata laluan |
| --- | --- | --- |
| Super Admin | `admin@example.com` | `password` |
| Klien | `client@example.com` | `password` |

Akaun ini hanya dibuat pada salinan di komputer. Jangan sekali-kali letak laman dengan kata laluan ini di internet.

## Mula dengan maklumat sendiri

Untuk menggantikan akaun latihan dan memilih jenis laman, jalankan:

```bash
php artisan cms:install --force
```

Arahan ini bertanya nama laman, jenis laman dan maklumat akaun anda. Akaun baharu anda menggantikan akaun latihan. Laman utama juga diganti, jadi buat ini sebelum mula membina.

## Berhenti dan mula semula

Tekan `Ctrl` + `C` dalam terminal untuk menghentikan laman. Jalankan `php artisan serve` dari folder yang sama untuk mula semula. Kandungan anda masih ada.

## Pindahkan laman ke hosting

Cara paling mudah ialah memindahkan datanya:

1. Pasang Mudah CMS di hosting dengan versi yang sama. Lihat [Pasang di cPanel](BM-Pasang-di-cPanel).
2. Pada laman di komputer, padam akaun latihan di **Pengguna** jika masih ada. Sandaran menyalin semua akaun, jadi sesiapa sahaja boleh log masuk ke laman sebenar anda dengannya. Kemudian matikan 2FA untuk semua akaun. Kod itu hanya berfungsi dengan laman yang membuatnya, dan laman di hosting akan menolak sandaran yang mengandunginya. Kemudian buka **Sistem & Sandaran** dan klik **Muat Turun Sandaran SQLite**.
3. Pada laman di hosting, buka **Sistem & Sandaran**, pergi ke **Pulihkan Sandaran** dan muat naik fail itu.
4. Salin semua isi folder `public/uploads` di komputer ke `public/uploads` di hosting. Fail sandaran tidak mengandungi gambar.
5. Salin juga tema anda sendiri dari folder `themes`, jika ada.
6. Log masuk semula dengan akaun dari laman di komputer, taip semula kata laluan emel atau token Telegram yang pernah disimpan, dan hidupkan semula 2FA.

Seterusnya: [Bina laman dari mula](BM-Bina-Laman-dari-Mula)
