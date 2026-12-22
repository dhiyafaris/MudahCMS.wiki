# Tetapan, emel dan notifikasi Telegram

## Tetapan laman

![Tetapan Laman](images/ms/settings.jpg)

Klien boleh mengubah lima kumpulan pertama. Yang lain untuk Super Admin.

| Kumpulan | Isinya |
| --- | --- |
| **Maklumat Umum** | Tajuk, slogan, zon waktu, logo, nota footer |
| **Hubungi & WhatsApp** | Telefon, WhatsApp, emel, alamat |
| **Pautan Media Sosial** | Sehingga 20. Platform dikenali daripada alamatnya. |
| **Metadata SEO Asas** | Tajuk dan penerangan untuk halaman yang tiada tajuk sendiri |
| **Tetapan E-Commerce Basic & Checkout** | Mata wang, cara bayaran, stok. Lihat [Bina kedai online](BM-Kedai-Online#2-tetapkan-bayaran). |
| **Modul Laman Web Aktif** | Hidupkan atau matikan bahagian laman |
| **Notifikasi (Emel & Bot Telegram)** | Makluman, diterangkan di bawah |
| **Keselamatan & Perlindungan Admin** | Lihat [Keselamatan dan kata laluan](BM-Keselamatan) |
| **Tetapan Teknikal (Super Admin Sahaja)** | Tema, bahasa panel admin, nama jenama anda, kunci struktur |

Taip nombor WhatsApp dengan kod negara tanpa tanda tambah atau jarak: `60123456789`.

## Pilih apa yang mahu dimaklumkan

Di bawah **Notifikasi (Emel & Bot Telegram)**, tandakan **Mesej Borang Hubungi baharu**, **Pesanan Kedai baharu**, atau kedua-duanya. Mesej dan pesanan sentiasa disimpan di laman, walaupun notifikasi gagal dihantar.

![Tetapan notifikasi](images/ms/settings-notifications.jpg)

## Emel

Emel bukan untuk notifikasi sahaja. **Lupa kata laluan?**, resit pelanggan dan kod log masuk melalui emel semuanya memerlukannya.

### Cara mudah

1. Tetapkan **Kaedah Penghantaran Emel** kepada **cPanel Auto Mail (Tanpa Tetapan SMTP)**.
2. Dalam **Emel Penerima**, taip siapa yang menerima notifikasi. Asingkan dengan koma jika lebih daripada satu. Jika kosong, emel hubungan di atas digunakan.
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
2. Buka bot baharu anda dan hantar `/start`. Bot itu tidak boleh menghantar mesej kepada anda sebelum itu.
3. Buka chat dengan **@userinfobot** untuk mendapatkan ID chat anda, iaitu satu nombor.
4. Dalam Mudah CMS, tandakan **Aktifkan notifikasi Bot Telegram** dan tampal kedua-duanya.
5. Klik **Simpan Perubahan**, kemudian **Hantar Ujian Telegram**.

Untuk memaklumkan satu pasukan, masukkan bot ke dalam group dan guna ID group itu, yang bermula dengan `-100`. Jika begitu, jangan guna Telegram untuk kod log masuk, kerana semua ahli group akan nampak.

Jaga token bot seperti kata laluan. Jika bocor, hantar `/revoke` kepada @BotFather dan tampal token baharu.

## Kata laluan yang disimpan

Kata laluan emel dan token bot disimpan secara disulitkan dan tidak dipaparkan lagi. Biarkan kotak kosong untuk mengekalkan yang tersimpan. Tandakan kotak buang untuk memadamnya.

## Jika ujian gagal

| Masalah | Cuba ini |
| --- | --- |
| Tiada apa yang sampai | Simpan dahulu. Ujian menggunakan tetapan yang sudah disimpan. |
| Sambungan gagal | Semak hos dan port. Sesetengah hosting menyekat pelayan mel luar, jadi guna peti mel cPanel sendiri. |
| Log masuk gagal | Guna alamat emel penuh, dan taip semula kata laluan |
| Telegram kata chat tidak dijumpai | Hantar `/start` kepada bot anda, kemudian semak ID |
