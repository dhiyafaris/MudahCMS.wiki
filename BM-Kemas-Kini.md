# Kemas kini dan cara undur

Kemas kini membaiki pepijat dan masalah keselamatan. Pasang tidak lama selepas ia keluar, pada waktu laman tidak sibuk.

Kandungan, gambar, tetapan, serta tema dan add-on anda sendiri dikekalkan.

## Kemas kini satu klik

Untuk laman versi 1.1.4 atau lebih baharu.

1. Buka **Sistem & Sandaran**. **Kemas kini perisian** memberitahu jika ada versi baharu. Laman juga menyemak sendiri kira-kira sekali sehari dan memaparkan notis pada papan pemuka. Jika notifikasi sudah ditetapkan, anda menerima satu mesej bagi setiap versi baharu. Anda juga boleh klik **Semak sekarang**.
2. Klik **Lihat apa yang baharu** untuk membacanya.
3. **Langkah 1: Muat turun sandaran penuh.** Taip kata laluan dan klik **Muat turun sandaran penuh**. Simpan fail itu di komputer.
4. **Langkah 2: Kemas kini.** Dalam masa 30 minit, tandakan **Saya telah menyimpan sandaran penuh di komputer saya.**, taip kata laluan sekali lagi dan klik butang kemas kini.
5. Biarkan halaman terbuka. Ia mengambil masa kira-kira seminit, dan pelawat nampak halaman yang memberitahu laman sedang dikemas kini.

![Skrin kemas kini](images/ms/update.jpg)

Laman memastikan muat turun itu tulen sebelum menggunakannya. Jika tidak, fail itu dipadam dan tiada apa-apa berubah. Jika versi baharu tidak dapat dimulakan dengan betul, versi lama dipasang semula secara automatik.

Jika anda pernah membuat tema dalam folder bernama `editorial`, `storefront` atau `showcase`, tema itu disimpan dengan nama baharu, seperti `editorial-custom`, kerana nama asalnya kini milik tema terbina. Jika tema itu sedang aktif, ia kekal aktif dan warnanya tidak berubah.

Selepas itu, semak laman utama, satu artikel, kedai dan borang hubungi.

## Undur kemas kini

Jika ada yang tidak kena selepas kemas kini, pergi ke **Batalkan kemas kini terakhir** di tempat yang sama, taip kata laluan dan klik **Batalkan kemas kini**. Hanya kemas kini terakhir boleh diundur, dan hanya sebelum anda memulakan yang seterusnya.

Apa sahaja yang ditambah atau diubah selepas kemas kini akan hilang, termasuk pesanan, artikel dan tetapan baharu. Jika ada pesanan masuk, eksport dahulu.

Anda kekal log masuk, dan mesej seperti "Kembali ke Mudah CMS 1.1.6." menunjukkan ia berjaya.

Jika proses itu berhenti separuh jalan, buka `/admin/system` dalam pelayar yang sama dan klik **Batalkan kemas kini** sekali lagi. Ia akan menyambung dari tempat ia berhenti.

Jika anda nampak **Selesaikan pemulihan versi lama**, ada fail yang tidak dapat dipulihkan. Kosongkan sedikit ruang cakera atau minta pihak hosting menyemak kebenaran folder, kemudian klik **Cuba lagi**. Anda tidak boleh memulakan kemas kini baharu sehingga ini selesai.

## Tersekat semasa kemas kini

Ini boleh berlaku jika pelayar ditutup terlalu awal.

1. Buka `/admin/system` dalam pelayar yang sama. Jika alamat log masuk sudah ditukar, gantikan `admin` dengannya.
2. Klik **Teruskan kemas kini**. Ia akan diselesaikan, atau versi lama dipasang semula.

Jika tidak boleh masuk dari pelayar itu, padam dua fail ini dalam File Manager cPanel. Kemudian log masuk, buka **Sistem & Sandaran** dan klik **Teruskan kemas kini**. Dua fail itu ialah:

- `storage/framework/down`
- `storage/framework/maintenance.php`

## Kemas kini secara manual

Guna cara ini jika skrin kemas kini mengatakan satu klik tidak boleh digunakan di pelayan anda, atau jika versi anda lebih lama.

1. Dalam **Sistem & Sandaran**, muat turun sandaran.
2. Jika anda pernah membuat tema dalam folder bernama `editorial`, `storefront` atau `showcase`, tukar nama folder itu dahulu, contohnya kepada `editorial-custom`. Nama itu kini milik tema terbina, dan fail anda akan ditimpa.
3. Dari [Releases](https://github.com/dhiyafaris/MudahCMS/releases), muat turun fail yang berakhir dengan `-upgrade.zip`.

   > Jangan guna ZIP yang satu lagi. ZIP itu untuk laman baharu, dan akan menggantikan pangkalan data anda dengan yang kosong.

4. Dalam File Manager, muat naik ke folder laman dan ekstrak di situ. Setuju untuk menggantikan fail. Kemudian padam ZIP.
5. Dalam **Sistem & Sandaran**, klik **Jalankan Kemas Kini Pangkalan Data**.
6. Klik **Kosongkan Semua Cache**.
7. Jika anda menetapkan versi PHP dalam MultiPHP Manager cPanel, buka dan klik Apply sekali lagi. ZIP itu menggantikan fail yang menyimpan tetapan tersebut.
8. Jika tema yang ditukar nama dalam langkah 2 sedang aktif sebelum itu, aktifkannya semula dalam **Studio Tema** dan tetapkan semula warnanya.

Kemas kini manual tidak boleh diundur dengan butang. Guna sandaran anda.

Jika sandaran penuh atau kemas kini satu klik terhenti dengan ralat pada versi 1.1.7 atau lebih lama, hos anda mungkin telah menutup beberapa fungsi PHP. Kemas kini secara manual sekali. Mulai versi 1.1.8, kemas kini satu klik turut berfungsi pada hos seperti itu.

## Dari versi 1.1.2 atau lebih lama

Versi 1.1.3 mengubah beberapa peraturan keselamatan. Baca [panduan naik taraf ke v1.1.3](https://github.com/dhiyafaris/MudahCMS/blob/main/docs/CPANEL-INSTALL.md) sebelum mula.

## Jika anda mengubah fail program

Kemas kini akan menggantikannya. Simpan perubahan anda dalam tema atau add-on sendiri, yang tidak disentuh oleh kemas kini.
