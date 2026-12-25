# Penyelesaian masalah dan soalan lazim

## Ada yang tidak kena

Cuba ini dahulu. Kebanyakan masalah selesai di sini.

1. Muat semula halaman, atau buka dalam tetingkap peribadi.
2. Pastikan anda sudah menyimpan, dan halaman itu **Diterbitkan**.
3. Dalam **Sistem & Sandaran**, klik **Kosongkan Semua Cache**.

## Laman tidak boleh dibuka

| Apa yang anda nampak | Apa perlu dibuat |
| --- | --- |
| Ralat 500 | Pastikan PHP 8.3 atau lebih baharu dalam cPanel. Kemudian buka `storage/logs/laravel.log` dalam File Manager. Ralat terbaharu ada di hujung fail. |
| `Failed to open required 'vendor/autoload.php'` | ZIP yang salah digunakan. Muat turun dari [Releases](https://github.com/dhiyafaris/MudahCMS/releases). |
| "readonly database" | Tetapkan folder `database` kepada 755 dan `database/database.sqlite` kepada 644 atau 664. |
| Halaman tanpa gaya | Fail `.htaccess` mungkin tiada. Hidupkan **Show Hidden Files** dalam File Manager dan semak. |
| Halaman kemas kini tidak hilang | Lihat [Kemas kini](BM-Kemas-Kini#tersekat-semasa-kemas-kini). |
| 403 pada semua halaman | Semak kebenaran folder. Folder 755 dan fail 644. |
| Versi PHP bertukar balik selepas kemas kini | Dalam MultiPHP Manager cPanel, pilih 8.3 dan klik Apply. |

## Log masuk

| Masalah | Apa perlu dibuat |
| --- | --- |
| Lupa kata laluan, telefon hilang atau lupa alamat | Lihat [Tidak boleh masuk](BM-Keselamatan#tidak-boleh-masuk) |
| "Terlalu banyak cubaan gagal" | Tunggu 15 minit |
| `/admin` tidak dijumpai | Alamat log masuk sudah ditukar. Tanya Super Admin anda. |
| "Halaman ini telah tamat masa" | Halaman dibuka terlalu lama. Kembali, salin apa yang anda taip, kemudian muat semula dan cuba lagi. |
| Tiada pautan **Lupa kata laluan?** | Emel laman belum hidup, atau alamat laman belum ditetapkan dalam `.env`. **Tetapan Laman** menunjukkan baris yang perlu ditambah. Lihat [emel](BM-Tetapan-dan-Notifikasi#emel). |

## Kandungan

### Perubahan saya tidak kelihatan

Lihat tiga langkah di atas. Jika anda menggunakan Cloudflare atau cache lain, kosongkan juga.

### "Orang lain telah menyimpan kandungan ini semasa anda membukanya"

Orang lain menyimpan perkara yang sama selepas anda membukanya. Versi anda belum disimpan. Klik simpan sekali lagi untuk menggantikan versi mereka, atau salin teks anda dan muat semula untuk melihat versi mereka. Lihat [Apabila dua orang menyunting halaman yang sama](BM-Papan-Pemuka#apabila-dua-orang-menyunting-halaman-yang-sama).

### Pembina Halaman kata saya telah dilog keluar

Biarkan halaman itu terbuka, kerana perubahan anda masih ada di situ. Log masuk semula dalam tab baharu, kembali dan simpan.

### Laman utama baharu tidak dipaparkan kepada pelawat

Halaman itu masih draf. Buka dalam Pembina Halaman, tandakan **Aktif** dan simpan.

### Satu seksyen hilang dari halaman

Modulnya mungkin dimatikan. Produk, galeri, pautan bio dan berita masing-masing memerlukan modulnya, dalam **Tetapan Laman**.

### Artikel berjadual tidak muncul

Semak zon waktu dalam **Tetapan Laman**, dan pastikan statusnya **Diterbitkan**, bukan **Draf**.

### Gambar tidak boleh dimuat naik

Mesti JPG, PNG, WebP atau GIF, dan 5 MB atau kurang. Foto HEIC dari iPhone perlu ditukar kepada JPG dahulu. Jika gambar kecil pun gagal, naikkan had muat naik dalam tetapan PHP di cPanel.

### Video tidak dimainkan

Hanya YouTube dan Vimeo boleh digunakan. Pastikan video itu tidak ditetapkan sebagai peribadi.

### Borang hubungi tidak kelihatan

Hidupkan **Borang Hubungi & Prospek** di bawah **Add-on**.

### Butang WhatsApp tiada atau salah

Semak nombor dalam **Tetapan Laman**. Bentuknya seperti `60123456789`. Kemudian pastikan **Butang WhatsApp Terapung** hidup di bawah **Add-on**, dan semak tetapan menu pada skrin **Halaman**.

### Saya terpadam halaman

Sejarah versi tidak boleh mengembalikannya. Super Admin boleh memulihkan [sandaran](BM-Sandaran) sebelum itu, tetapi semua yang ditambah selepasnya akan hilang.

## Kedai

### Pelanggan tidak boleh menempah

Tiada cara bayaran yang sedia. Tambah nombor WhatsApp, atau maklumat bank, dalam **Tetapan Laman**.

### Pesanan dibatalkan sendiri

Pesanan itu tidak dibayar dalam masa yang ditetapkan. Tetapkan semula kepada **Disahkan** jika pelanggan masih mahu, atau ubah bilangan jam dalam **Tetapan Laman**.

### Bilangan stok salah

Pesanan yang dibatalkan memulangkan stok, begitu juga pesanan belum dibayar yang dipadam. Sunting produk dan taip bilangan yang betul.

### Tiada notifikasi untuk pesanan baharu

Hantar ujian dari [notifikasi](BM-Tetapan-dan-Notifikasi), dan pastikan **Pesanan Kedai baharu** ditandakan.

## Tema, add-on dan AI

### Tema atau add-on ditolak

Mesej ralat menyebut fail mana dan sebabnya. Lihat [Studio AI](BM-Studio-AI#jika-ditolak).

### Add-on hilang selepas kemas kini ke 1.1.8

Versi 1.1.8 menyemak add-on dengan lebih ketat, dan add-on yang melanggar peraturan tidak dimuatkan. Tiga add-on terbina tidak terjejas. Minta pembuatnya mengikut [peraturan templat](BM-Bina-Tema-atau-Add-on#peraturan), kemudian muat naik semula.

### "Tidak semua fail dapat disimpan, jadi tiada apa-apa yang dipasang"

Ruang cakera penuh atau ada folder yang tidak boleh ditulis. Tema atau add-on lama anda tidak berubah. Kosongkan sedikit ruang hosting, pastikan folder `themes` dan `addons` ditetapkan kepada 755, kemudian cuba lagi.

### Reka bentuk rosak selepas tema diubah

Dalam **Studio Tema**, aktifkan satu tema terbina supaya laman berfungsi semula. Kemudian betulkan salinan anda.

### Studio AI kata permintaan gagal

Semak kunci API, dan pastikan akaun anda dengan penyedia itu ada kredit. Jika nama model sudah tidak ditawarkan, pilih yang lebih baharu.

## Sandaran

### Sandaran harian terakhir gagal

Ruang cakera mungkin penuh. Kosongkan sedikit ruang, kemudian klik **Simpan sandaran sekarang** dalam **Sistem & Sandaran**. Sebabnya ada dalam `storage/logs/laravel.log`.

## Soalan lazim

### Betul percuma?

Ya, termasuk untuk kerja klien. Anda hanya membayar hosting dan domain. Penyedia AI mungkin mengenakan bayaran jika anda guna kunci sendiri.

### Boleh saya caj klien untuk laman yang dibina dengannya?

Boleh.

### Boleh saya buang nama Mudah CMS?

Dalam menu admin klien, boleh. Lihat [Menambah klien](BM-Menambah-Klien#guna-nama-anda-sendiri). Footer laman web memaparkan teks anda sendiri.

### Boleh jalankan beberapa laman pada satu akaun hosting?

Boleh. Pasang sekali untuk setiap laman, dalam folder domain atau subdomainnya sendiri.

### Boleh pasang dalam folder, seperti `domainanda.com/web`?

Boleh. Ekstrak ZIP ke dalam folder itu dan buka alamat tersebut.

### Boleh pelanggan bayar dengan kad atau FPX?

Tidak secara terus. Anda boleh letak pautan bayaran dari servis lain pada satu butang.

### Boleh laman web dalam dua bahasa?

Setiap laman ada satu bahasa untuk menu dan labelnya. Halaman boleh ditulis dalam apa-apa bahasa, dan anda boleh membuat halaman berasingan untuk setiap satu.

### Boleh pindah dari WordPress?

Tiada alat import. Salin teks dan gambar, dan kekalkan alamat halaman yang sama jika boleh.

### Berapa ramai pelawat boleh ditampung?

Bergantung pada hosting anda. SQLite sesuai untuk laman kecil dan sederhana. Untuk kedai atau laman berita yang sangat sibuk, guna sistem yang dibina untuk itu.

### Bagus untuk Google?

Setiap halaman dan artikel ada tajuk dan penerangan carian, dan laman membuat `sitemap.xml` dan `robots.txt` sendiri. Tambah alamat `domainanda.com/sitemap.xml` dalam Google Search Console. Selebihnya bergantung pada kandungan.

### Perlu notis kuki?

Statistik pelawat tidak menggunakan kuki. Laman menetapkan satu kuki supaya borang dan checkout berfungsi. Fon yang dipilih dari Google Fonts dimuatkan dari Google. Jika anda menambah video atau kandungan luar lain, semak peraturan di negara anda.

## Arahan kecemasan

Buka **Terminal** dalam cPanel, masuk ke folder laman, kemudian jalankan yang perlu:

| Arahan | Fungsinya |
| --- | --- |
| `php artisan cms:reset-password anda@example.com` | Menetapkan kata laluan baharu |
| `php artisan cms:reset-2fa anda@example.com` | Mematikan 2FA untuk akaun itu |
| `php artisan cms:reset-admin-path` | Mengembalikan alamat log masuk ke `/admin` |
| `php artisan cms:rotate-key` | Memberi laman kunci rahsia baharu |
| `php artisan optimize:clear` | Membuang salinan halaman dan tetapan yang tersimpan |

## Minta bantuan

Buka [issue di GitHub](https://github.com/dhiyafaris/MudahCMS/issues) dengan:

- Versi Mudah CMS anda, tertera di bahagian bawah panel admin untuk Super Admin
- Versi PHP anda, dalam **Sistem & Sandaran**
- Apa yang anda buat, apa yang anda jangka dan apa yang berlaku
- Ralat dari `storage/logs/laravel.log`, jika ada

Buang kata laluan, emel dan maklumat pelanggan sebelum menghantar.
