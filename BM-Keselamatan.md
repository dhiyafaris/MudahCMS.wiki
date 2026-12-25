# Keselamatan dan kata laluan

## Buat ini dahulu

1. Guna kata laluan panjang yang tidak digunakan di tempat lain.
2. Hidupkan pengesahan dua faktor untuk setiap Super Admin.
3. Pastikan laman sentiasa [dikemas kini](BM-Kemas-Kini).
4. Simpan [sandaran](BM-Sandaran) di luar pelayan.

## Tukar kata laluan

Buka **Akaun Saya**, taip kata laluan semasa, kemudian kata laluan baharu dua kali. Sekurang-kurangnya 8 aksara, ada huruf dan nombor, dan kata laluan yang terlalu biasa ditolak. Peranti anda yang lain akan dilog keluar, dan alat AI yang disambung memerlukan token baharu.

## Pengesahan dua faktor (2FA)

Dengan 2FA, log masuk memerlukan kata laluan dan kod 6 digit. Orang yang mencuri kata laluan anda masih tidak boleh masuk.

![Pilihan 2FA](images/ms/two-factor.jpg)

### Dengan aplikasi

Ini pilihan terbaik, kerana ia berfungsi tanpa internet atau emel.

1. Pasang Google Authenticator, Authy, 1Password atau aplikasi seumpamanya.
2. Buka **Akaun Saya** dan pergi ke **Pengesahan Dua Faktor (2FA)**.
3. Taip kata laluan semasa dan klik **Tetapkan Aplikasi Authenticator**.
4. Imbas kod QR dengan aplikasi itu.
5. Taip 6 digit dan klik **Sahkan & Aktifkan 2FA**.
6. Salin 8 kod pemulihan dan simpan di tempat selain telefon anda.

Setiap kod pemulihan boleh digunakan sekali, menggantikan 6 digit. Gunakannya jika telefon hilang. Set baharu boleh dibuat dari skrin yang sama.

### Dengan emel atau Telegram

**Aktifkan OTP Emel** menghantar kod ke emel akaun anda. Ia memerlukan [emel laman](BM-Tetapan-dan-Notifikasi#emel) yang berfungsi. **Aktifkan OTP Telegram** hanya untuk Super Admin, dan Telegram perlu ditetapkan dahulu. Kodnya dihantar ke chat yang sama dengan notifikasi, jadi jangan guna jika chat itu sebuah group atau milik klien.

### Wajibkan untuk semua

Dalam **Tetapan Laman**, di bawah **Keselamatan & Perlindungan Admin**, tandakan **Wajibkan Pengesahan 2-Faktor (2FA) untuk semua akaun Admin & Editor**. Sesiapa yang belum ada akan diminta menetapkannya pada lawatan seterusnya.

## Tukar alamat log masuk

Bot mencuba `/admin` pada setiap laman web yang dijumpai. Anda boleh memindahkannya:

1. Buka **Tetapan Laman** dan pergi ke **Keselamatan & Perlindungan Admin**.
2. Dalam **URL Log Masuk Admin Tersuai**, taip perkataan rahsia, seperti `portal-studio`. Guna 3 hingga 40 huruf kecil, nombor atau sengkang.
3. Simpan, dan tandakan alamat baharu itu dalam pelayar anda.

![Tetapan keselamatan](images/ms/settings-security.jpg)

Alamat lama kemudian memaparkan "tidak dijumpai". Beritahu klien anda alamat yang baharu. Jika terlupa, lihat [Tidak boleh masuk](#tidak-boleh-masuk).

## Kata laluan salah

Selepas 5 cubaan salah, log masuk disekat selama 15 minit. Jika **Hantar amaran Emel / Telegram apabila berlaku sekatan brute-force** ditandakan, amaran dihantar ke alamat yang ditetapkan untuk [notifikasi](BM-Tetapan-dan-Notifikasi). Selepas 5 kod 2FA salah, tempoh menunggu ialah 10 minit. Jika kata laluan salah 5 kali di dalam panel admin, kotak kata laluan itu dikunci selama 15 minit.

Jika laman anda menggunakan Cloudflare, tambah `TRUSTED_PROXIES=cloudflare` dalam fail `.env`. Tanpanya, semua pelawat boleh kelihatan seperti seorang, dan satu penyerang boleh menyebabkan semua orang disekat.

## Lihat di mana anda log masuk

**Akaun Saya** menyenaraikan **Sesi Pelayar Aktif**. Log keluar satu peranti, atau guna **Log Keluar Semua Peranti Lain**. Buat ini jika telefon atau laptop hilang. **Log Keluar Semua Peranti Lain** juga membatalkan token AI anda.

## Log keselamatan

**Sistem & Sandaran** ada **Log Audit Keselamatan** dengan 60 kejadian terbaharu: log masuk, cubaan gagal, perubahan pengguna dan perubahan maklumat bayaran.

Log ini menyimpan 200 rekod terakhir. Log masuk yang gagal dan kejadian lain daripada orang yang tidak log masuk disimpan berasingan, sehingga 100, jadi serangan tidak boleh menolak keluar rekod yang lain.

![Log keselamatan](images/ms/audit-log.jpg)

Jika maklumat bayaran berubah tanpa anda tahu sebabnya, semak nombor akaun bank di laman dengan segera.

## Tidak boleh masuk

Lupa kata laluan:
- Klik **Lupa kata laluan?** pada halaman log masuk, jika ada. Ia memerlukan emel laman, dan alamat laman sendiri dalam `.env`.
- Atau minta Super Admin lain menetapkan yang baharu di **Pengguna**.
- Atau guna terminal: `php artisan cms:reset-password anda@example.com`

Kehilangan peranti 2FA:
- Taip salah satu kod pemulihan menggantikan 6 digit.
- Atau minta Super Admin lain mengklik **Tetap Semula 2FA** pada akaun anda. Mereka perlu menaip kata laluan sendiri.
- Atau guna terminal: `php artisan cms:reset-2fa anda@example.com`

Lupa alamat log masuk:
- Dalam File Manager cPanel, buka `.env`, tambah baris `MUDAH_ADMIN_PATH=admin` dan simpan. Log masuk di `/admin`. Selagi baris itu ada, alamat tidak boleh ditukar dalam **Tetapan Laman**.
- Atau, jika baris itu tiada dalam `.env`, guna terminal: `php artisan cms:reset-admin-path`

Untuk terminal, buka **Terminal** dalam cPanel dan masuk ke folder laman dahulu, contohnya `cd public_html`.

## Apa yang sudah dilindungi

- Pelawat tidak boleh membuka pangkalan data, fail `.env` atau fail program
- Tema dan add-on tidak boleh menjalankan PHP, dan skrip dari laman lain disekat
- Teks daripada editor dibersihkan sebelum dipaparkan
- Borang, log masuk dan checkout ada had penggunaan
- Kata laluan, token dan kunci yang disimpan semuanya disulitkan

Terjumpa masalah keselamatan? Jangan tulis dalam issue awam. Guna [laporan peribadi di GitHub](https://github.com/dhiyafaris/MudahCMS/security).
