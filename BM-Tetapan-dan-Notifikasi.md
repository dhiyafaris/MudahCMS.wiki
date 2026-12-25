# Tetapan, emel dan notifikasi Telegram

## Tetapan laman

![Tetapan Laman](images/ms/settings.jpg)

Klien boleh mengubah lima kumpulan pertama. Yang lain untuk Super Admin.

| Kumpulan | Isinya |
| --- | --- |
| **Maklumat Umum** | Tajuk, slogan, zon waktu, logo, nota footer |
| **Hubungi & WhatsApp** | Telefon, WhatsApp, emel, alamat. Pelawat nampak semua ini. |
| **Pautan Media Sosial** | Sehingga 20. Platform dikenali daripada alamatnya. |
| **Metadata SEO Asas** | Tajuk dan penerangan untuk halaman yang tiada tajuk sendiri |
| **Tetapan E-Commerce Basic & Checkout** | Mata wang, cara bayaran, stok. Lihat [Bina kedai online](BM-Kedai-Online#2-tetapkan-bayaran). |
| **Modul Laman Web Aktif** | Hidupkan atau matikan bahagian laman |
| **Notifikasi (Emel & Bot Telegram)** | Makluman, diterangkan di bawah |
| **Keselamatan & Perlindungan Admin** | Lihat [Keselamatan dan kata laluan](BM-Keselamatan) |
| **Tetapan Teknikal (Super Admin Sahaja)** | Tema, bahasa panel admin, nama jenama anda, kunci struktur |

Taip nombor WhatsApp dengan kod negara tanpa tanda tambah atau jarak: `60123456789`.

## Pilih apa yang mahu dimaklumkan

Di bawah **Notifikasi (Emel & Bot Telegram)**, tandakan yang anda mahu: **Mesej Borang Hubungi baharu**, **Pesanan Kedai baharu** dan **Versi baharu Mudah CMS**. Mesej dan pesanan sentiasa disimpan di laman, walaupun notifikasi gagal dihantar.

![Tetapan notifikasi](images/ms/settings-notifications.jpg)

## Emel

Emel bukan untuk notifikasi sahaja. **Lupa kata laluan?**, resit pelanggan dan kod log masuk melalui emel semuanya memerlukannya.

### Cara mudah

1. Tetapkan **Kaedah Penghantaran Emel** kepada **cPanel Auto Mail (Tanpa Tetapan SMTP)**.
2. Dalam **Emel Penerima**, taip siapa yang menerima notifikasi. Asingkan dengan koma jika lebih daripada satu. Jika kosong, emel hubungan di atas digunakan. Apabila menyerahkan laman kepada klien, tukar kepada alamat klien.
3. Klik **Simpan Perubahan**.
4. Klik **Hantar Emel Ujian**, dan semak folder spam juga.

### Jika emel masuk spam atau tidak sampai

Guna peti mel sebenar untuk menghantarnya:

1. Dalam cPanel, buka **Email Accounts** dan buat satu, contohnya `website@domainanda.com`.
2. Dalam Mudah CMS, pilih **SMTP Tersuai (Webmail cPanel / Gmail / Brevo)**.
3. Isi butirannya:

| Medan | Biasanya |
| --- | --- |
| **Hos SMTP** | `mail.domainanda.com` |
| **Port SMTP** | 465 dengan SSL, atau 587 dengan TLS |
| **Nama Pengguna SMTP** | Alamat emel penuh |
| **Kata Laluan SMTP** | Kata laluan peti mel itu |
| **Alamat Emel Pengirim (Pilihan)** | Alamat yang sama dengan nama pengguna |

4. Simpan, kemudian hantar ujian.

Untuk Gmail, hosnya `smtp.gmail.com`, dan anda perlukan kata laluan aplikasi daripada akaun Google. Kata laluan biasa tidak berfungsi.

Skrin **Email Deliverability** dalam cPanel menunjukkan sama ada rekod SPF dan DKIM domain anda betul. Membetulkannya membantu emel tidak masuk spam.

## Telegram

Notifikasi Telegram percuma dan sampai dalam beberapa saat.

1. Dalam Telegram, buka chat dengan **@BotFather** dan hantar `/newbot`. Jawab soalannya, kemudian salin token yang diberi.
2. Dalam Mudah CMS, tampal token di **Token Bot Telegram** dan klik **Sambung Telegram**.
3. Klik butang yang muncul untuk membuka bot anda, kemudian tekan **Start**. Jika Telegram berada di peranti lain, hantar mesej pendek yang dipaparkan pada halaman itu kepada bot anda.
4. Kembali ke halaman tadi. Ia akan memaparkan **Sudah bersambung dan disimpan**, dan bot anda menghantar mesej pertamanya.

Bot ini hanya menghantar notifikasi. Ia tidak membalas mesej anda, dan itu perkara biasa.

Untuk memaklumkan satu pasukan, masukkan bot ke dalam group dan hantar mesej pendek daripada langkah 3 dalam group itu. Jika begitu, jangan guna Telegram untuk kod log masuk, kerana semua ahli group akan nampak.

Jika sambungan tidak berjaya, buka **Masukkan Chat ID sendiri**, taip ID itu, simpan, kemudian klik **Hantar Ujian Telegram**. Langkah ini untuk v1.1.8 dan ke atas. Pada versi lama, masukkan token dan Chat ID sendiri; bot seperti **@userinfobot** boleh memberitahu Chat ID anda.

Jaga token bot seperti kata laluan. Jika bocor, hantar `/revoke` kepada @BotFather dan tampal token baharu.

## Kata laluan yang disimpan

Kata laluan emel dan token bot disimpan secara disulitkan dan tidak dipaparkan lagi. Biarkan kotak kosong untuk mengekalkan yang tersimpan. Tandakan kotak buang untuk memadamnya.

## Jika ujian gagal

| Masalah | Cuba ini |
| --- | --- |
| Tiada apa yang sampai | Simpan dahulu. Ujian menggunakan tetapan yang sudah disimpan. |
| Sambungan gagal | Semak hos dan port. Sesetengah hosting menyekat pelayan mel luar, jadi guna peti mel cPanel sendiri. |
| Emel berhenti selepas kemas kini ke 1.1.8 | Dengan **TLS**, pelayan mel mesti menyokong penyulitan. Jika tidak, pilih **SSL** dengan port 465. |
| Log masuk gagal | Guna alamat emel penuh, dan taip semula kata laluan |
| Bot anda belum boleh menghantar mesej ke chat | Klik **Sambung Telegram**, buka bot anda dan tekan **Start** |
