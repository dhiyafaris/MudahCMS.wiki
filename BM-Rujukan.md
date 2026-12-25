# Rujukan tetapan dan arahan

## Had

| Perkara | Had |
| --- | --- |
| Muat naik gambar | 5 MB setiap satu, 20 sekali gus |
| Jenis gambar | JPG, PNG, WebP, GIF |
| Seksyen pada satu halaman | 50 |
| Item dalam satu seksyen, seperti kad atau soalan | 24 |
| Versi yang disimpan bagi setiap item | 20 |
| Pautan sosial | 20 |
| Ringkasan artikel | 600 aksara |
| Nama kategori | 80 aksara |
| Teks alt | 255 aksara |
| Produk dalam satu pesanan | 50 jenis, 99 unit setiap satu |
| Pesanan belum dibayar daripada seorang pelawat | 10 dalam dua jam |
| Harga tertinggi | 999,999.99 |
| Sandaran tersimpan | 7 harian, 10 manual, 3 sebelum pemulihan |
| Fail sandaran untuk dipulihkan | 200 MB |
| ZIP tema | 10 MB |
| ZIP add-on | 5 MB |
| Isi setiap ZIP | 120 fail, 15 MB selepas dinyahzip |
| Tema buatan AI | 30 fail, 200 KB setiap satu, 1 MB keseluruhan |
| Produk atau foto yang dipaparkan sekali gus dalam satu seksyen | 60, kemudian **Muat lagi** |
| Log keselamatan | Memaparkan 60 kejadian terbaharu. Menyimpan 200, serta 100 daripada orang yang tidak log masuk. |

## Had masa

| Perkara | Tempoh |
| --- | --- |
| Log masuk disekat selepas 5 kata laluan salah | 15 minit |
| Log masuk disekat selepas 5 kod 2FA salah | 10 minit |
| Kotak kata laluan di dalam panel admin dikunci selepas 5 kata laluan salah | 15 minit |
| Butang kemas kini selepas sandaran penuh | 30 minit |
| Pesanan belum dibayar dibatalkan | 48 jam, boleh diubah |
| Pesanan yang bayarannya sedang disemak | Tiga kali lebih lama |
| Pautan pesanan pelanggan | 90 hari |
| Token AI | 30 hari, 90 hari, 1 tahun, atau tidak tamat |

## Alamat

| Alamat | Apa itu |
| --- | --- |
| `/admin` | Panel admin, kecuali anda menukarnya |
| `/news` | Blog, kecuali anda menukar namanya |
| `/sitemap.xml` | Senarai halaman untuk enjin carian |
| `/robots.txt` | Peraturan untuk enjin carian |
| `/install` | Borang pemasangan. Tidak berfungsi lagi selepas selesai. |

## Pautan lompat dalam Pembina Halaman

`#contact`, `#features`, `#pricing`, `#shop-catalog`

## Kod pendek

| Kod | Memaparkan |
| --- | --- |
| `[addon:contact-form]` | Borang hubungi |
| `[addon:nama-folder]` | Mana-mana add-on yang hidup |

## Arahan

Jalankan dari folder laman.

| Arahan | Fungsinya |
| --- | --- |
| `php artisan cms:install` | Memasang laman dari terminal |
| `php artisan cms:make-theme tema-saya` | Menyalin tema untuk memulakan tema sendiri |
| `php artisan cms:make-addon addon-saya` | Membuat add-on baharu |
| `php artisan cms:package-cpanel` | Membuat ZIP untuk dimuat naik ke cPanel |
| `php artisan cms:reset-password EMEL` | Menetapkan kata laluan baharu |
| `php artisan cms:reset-2fa EMEL` | Mematikan 2FA untuk satu akaun |
| `php artisan cms:reset-admin-path` | Mengembalikan alamat log masuk ke `/admin`, kecuali `.env` ada `MUDAH_ADMIN_PATH` |
| `php artisan cms:rotate-key` | Membuat kunci rahsia baharu dan menyulitkan semula kata laluan tersimpan |

### Pilihan arahan

`cms:install`

| Pilihan | Nilai |
| --- | --- |
| `--mode` | `business`, `landing`, `link-in-bio`, `gallery`, `ecommerce` atau `blog` |
| `--locale` | `en` atau `ms` |
| `--title`, `--tagline`, `--whatsapp` | Maklumat laman |
| `--admin-name`, `--admin-email`, `--admin-password` | Akaun anda |
| `--no-demo` | Tanpa kandungan contoh |
| `--force` | Memasang semula. Baca amaran di bawah. |

> `--force` menggantikan laman utama dengan susunan permulaan, bertukar kepada tema starter, dan menimpa tajuk laman, slogan, nombor WhatsApp, maklumat carian dan mata wang. Sejarah versi tidak boleh mengembalikan laman utama itu. Halaman lain, artikel, produk dan pesanan kekal. Buat sandaran dahulu, dan jangan guna untuk membetulkan masalah log masuk. Untuk itu, guna `cms:reset-password`.

- `cms:make-theme`: `--name="Nama paparan"` dan `--from=starter`
- `cms:make-addon`: `--name="Nama paparan"` dan `--slot=shortcode`
- `cms:package-cpanel`: `--output=laluan` dan `--upgrade`, yang membuat ZIP tanpa data anda. Tanpa `--upgrade`, ia menolak jika laman sudah ada pengguna.
- `cms:rotate-key`: selepas ini, sandaran lama tidak boleh dipulihkan jika ada pengguna yang memakai aplikasi authenticator. Arahan ini menyimpan sandaran baharu untuk anda.

## Tetapan dalam `.env`

Kebanyakan orang tidak perlu membuka fail ini. Jangan kongsi dengan sesiapa.

| Baris | Fungsinya |
| --- | --- |
| `APP_URL` | Alamat laman anda, digunakan dalam emel dan pautan |
| `APP_KEY` | Kunci rahsia. Jangan kongsi atau ubah sendiri. |
| `MUDAH_ADMIN_PATH` | Menetapkan alamat log masuk, contohnya `admin` |
| `TRUSTED_PROXIES` | Tetapkan kepada `cloudflare` jika laman menggunakan Cloudflare |

Selepas mengubahnya, klik **Kosongkan Semua Cache** dalam **Sistem & Sandaran**.

## Di mana semuanya disimpan

| Folder atau fail | Isinya | Diganti semasa kemas kini? |
| --- | --- | --- |
| `database/database.sqlite` | Semua kandungan | Tidak |
| `public/uploads` | Gambar | Tidak |
| `.env` | Tetapan dan kunci rahsia | Tidak |
| `themes/tema-anda` | Tema anda sendiri | Tidak |
| `addons/addon-anda` | Add-on anda sendiri | Tidak |
| `themes/starter`, `editorial`, `storefront`, `showcase` | Tema terbina | Ya |
| `addons/announcement-bar`, `contact-form`, `whatsapp-float` | Add-on terbina | Ya |
| `storage/logs/laravel.log` | Log ralat | Tidak |
| `app`, `resources`, `vendor` | Program | Ya |

## Fail dalam tema atau add-on

Lihat [Bina tema atau add-on sendiri](BM-Bina-Tema-atau-Add-on).
