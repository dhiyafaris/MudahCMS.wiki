# Studio AI

Studio AI menukar penerangan anda menjadi tema atau add-on. Hanya Super Admin boleh membukanya.

Ada dua tab, **Studio Tema AI** dan **Studio Add-on AI**, dan tiga cara menggunakannya:

| Cara | Apa yang perlu | Sesuai untuk |
| --- | --- | --- |
| [Salin dan tampal](#salin-dan-tampal-percuma) | Mana-mana chat AI, yang percuma pun boleh | Mencuba |
| [Kunci API sendiri](#guna-kunci-api-sendiri) | Kunci daripada penyedia AI | Kegunaan kerap |
| [Sambung alat luar](#sambung-alat-ai-luar) | Alat yang menyokong MCP atau permintaan web | Pembangun |

Walau apa pun caranya, hasilnya diimbas sebelum dipasang. PHP dan JavaScript ditolak.

![Studio AI](images/ms/ai-studio.jpg)

## Salin dan tampal, percuma

Boleh digunakan dengan ChatGPT, Gemini, Claude dan chat lain yang seumpamanya.

1. Buka **Studio AI** dan pergi ke **Mod AI Salin-Tampal Percuma (ChatGPT / Gemini / Claude Web)**.
2. Taip nama folder, seperti `kopi-warm`.
3. Terangkan reka bentuk yang anda mahu.
4. Klik **Salin Prompt Penuh**. Semua peraturan yang AI perlu ikut disertakan sekali.
5. Tampal dalam chat AI anda dan hantar.
6. Apabila jawapan siap, guna butang salin pada kotak kod dalam chat itu.
7. Tampal di **Langkah 2: Tampal Output Tema AI Di Sini**.
8. Biarkan kotak terbitkan tidak ditandakan, supaya anda boleh melihatnya dahulu.
9. Klik **Sahkan & Import Tema**.

![Cara salin dan tampal](images/ms/ai-prompt.jpg)

Jawapan mesti berakhir dengan `=== END_THEME ===`. Jika terhenti awal, minta chat itu "hantar semula semuanya, lebih pendek, dalam satu kotak kod".

## Guna kunci API sendiri

1. Di bawah **Tetapan Penyedia AI (BYOK Disulitkan)**, pilih penyedia: Google Gemini, OpenAI, Anthropic, OpenRouter, atau servis lain yang serasi dengan OpenAI. Untuk yang terakhir, isi juga **URL Endpoint Tersuai (Untuk OpenAI-Compatible sahaja)**.
2. Tampal kunci API anda. Biarkan nama model seperti sedia ada, atau klik **Tunjuk model yang ada** untuk melihat model yang ditawarkan penyedia anda sekarang dan pilih satu.
3. Klik **Simpan Perubahan**.
4. Terangkan tema anda dan klik **Jana & Imbas Keselamatan Tema**.
5. Biarkan halaman terbuka. Biasanya kurang seminit, tetapi boleh mengambil beberapa minit.

Syarikat AI menamatkan model lama dari semasa ke semasa. Jika model anda sudah tiada, Studio AI bertukar kepada model yang disyorkan oleh Mudah CMS, mencuba semula, menyimpan pertukaran itu dan memberitahu anda. Ini tidak termasuk endpoint tersuai. Jika model di situ tidak lagi berfungsi, atau model yang disyorkan pun sudah tiada, klik **Tunjuk model yang ada**, pilih yang lain dan simpan.

Jika anda menukar penyedia atau alamat tersuai, kunci yang disimpan akan dibuang, jadi tampal kunci untuk penyedia baharu.

Kunci disimpan secara disulitkan dan tidak dipaparkan lagi. Penyedia mungkin mengenakan bayaran bagi setiap permintaan, jadi semak harganya. Penerangan anda dihantar kepada penyedia itu, jadi jangan masukkan maklumat peribadi.

## Semak sebelum terbit

Di bawah **Pratonton & Terbitkan Tema Dipasang**, klik **Pratonton Langsung**. Pelawat masih nampak tema semasa anda. [Tema](BM-Tema#lihat-tema-sebelum-bertukar) menerangkan cara pratonton berfungsi.

Semak ini dahulu:

- [ ] Teks mudah dibaca pada semua warna latar
- [ ] Menu berfungsi di telefon
- [ ] Artikel, halaman biasa dan kedai kelihatan betul
- [ ] Borang hubungi boleh dibaca

Kemudian klik **Terbitkan Sekarang**. Untuk kembali, aktifkan tema lama anda dalam **Studio Tema**.

## Tulis penerangan yang baik

Beritahu untuk siapa laman itu, suasananya, warnanya, dan satu atau dua permintaan susun atur. Butiran sebenar lebih membantu daripada perkataan seperti "moden" atau "cantik". Anda boleh menulis dalam Bahasa Melayu atau Inggeris.

### Contoh untuk tema

Kafe:

> Tema mesra untuk kopitiam kejiranan. Latar krim, teks coklat gelap, butang hijau tua. Tajuk besar dan ramah. Kad berbucu bulat dengan garisan nipis. Menu satu baris dengan logo di kiri.

Klinik:

> Tema tenang untuk klinik keluarga. Latar putih, teks biru tua, butang hijau kebiruan. Huruf ringkas dan mudah dibaca untuk warga emas. Jarak yang luas antara seksyen. Tiada seksyen gelap.

Jurugambar:

> Tema gelap untuk jurugambar perkahwinan. Latar hampir hitam, teks putih gading, pautan emas pudar. Header nipis, teks menu kecil, tiada bucu bulat. Gambar perlu lebih menonjol daripada teks.

Pusat tuisyen:

> Tema ceria untuk pusat tuisyen. Latar putih, teks biru tua, butang oren. Tajuk tebal dan kad kuning pudar. Mesti nampak kemas di mata ibu bapa, bukan seperti permainan kanak-kanak.

Link-in-bio:

> Tema untuk halaman pautan pencipta kandungan kecantikan. Latar merah jambu pudar, teks ungu gelap, butang bujur penuh. Foto profil bulat, semuanya di tengah, lajur sempit.

Kumpulan komuniti:

> Tema ringkas dan boleh dipercayai untuk persatuan penduduk. Latar putih gading, teks hitam, pautan merah tua. Tajuk seperti surat khabar, tarikh mudah dilihat, tiada bayang.

### Perbaiki tema sedia ada

Cara ini memerlukan kunci API. Dalam **Ubah Suai Tema Sedia Ada (Pilihan)**, pilih tema permulaan, kemudian terangkan hanya apa yang perlu berubah:

> Kekalkan semuanya, tetapi jadikan latar header hijau tua dengan teks putih, dan butang berbentuk segi empat.

Hasilnya disimpan di bawah nama folder yang anda taip. Guna nama baharu untuk mendapatkan draf berasingan. Jika anda menaip nama tema yang sedang aktif, pelawat terus nampak perubahannya, walaupun fail lama disimpan dalam [Sejarah versi](BM-Sejarah-Versi). Anda boleh bermula dengan tema terbina, tetapi mesti menyimpannya dengan nama baharu.

## Buat add-on

Buka tab **Studio Add-on AI**. Langkahnya sama, dengan satu pilihan tambahan: **Slot Paparan**, iaitu tempat ia muncul. Pilih shortcode jika anda mahu meletakkannya sendiri.

![Prompt add-on](images/ms/ai-addon-prompt.jpg)

### Contoh untuk add-on

Waktu operasi:

> Kad yang menyenaraikan waktu operasi setiap hari, dengan alamat di bawahnya. Benarkan saya mengubah setiap baris. Guna jadual yang muat di telefon.

Jalur promosi:

> Jalur nipis di bahagian atas laman dengan satu mesej pendek dan satu pautan. Benarkan saya mengubah teks, pautan dan kedua-dua warna.

Lencana kepercayaan:

> Satu baris empat perkara ringkas dengan ikon kecil: sijil halal, penghantaran percuma di Lembah Klang, bayar semasa terima, bisnes keluarga sejak 1998. Benarkan saya mengubah setiap satu. Dua sebaris di telefon.

Senarai harga:

> Senarai harga dua lajur untuk salun rambut. Saya akan taip satu item setiap baris, dengan nama dan harga dipisahkan tanda |.

Kad lokasi:

> Kad dengan nama kedai, alamat, nota tempat letak kereta dan butang yang membuka Google Maps. Benarkan saya mengubah semuanya.

Kotak **Aktifkan add-on ini serta-merta selepas lulus semakan keselamatan** sudah ditandakan dari awal, jadi add-on terus dipaparkan sebaik diimport. Buang tandanya jika mahu melihat tetapan dahulu, kemudian hidupkan di bawah **Add-on**.

### Apa yang add-on tidak boleh buat

Tiada JavaScript, jadi tiada kiraan detik, pop-up yang terbuka sendiri, chat langsung atau kalkulator. Add-on tidak boleh menyimpan maklumat atau berhubung dengan servis lain. Bahagian yang dibuka dan ditutup boleh dibuat dengan HTML biasa, jadi soalan lazim atau senarai lungsur masih boleh.

## Jika ditolak

Mesej ralat menyatakan peraturan mana yang dilanggar. Salin mesej itu ke chat AI anda bersama:

> Mudah CMS menolak kod ini. Betulkan masalah di bawah dan hantar semula kod penuh dalam satu kotak.

| Mesej tentang | Punca biasa |
| --- | --- |
| PHP atau Blade | AI menulis kod untuk sistem lain. Minta templat biasa. |
| JavaScript atau `onclick` | Minta CSS sahaja |
| Fail atau slot tiada | Jawapan terpotong |
| JSON tidak sah | Ada yang hilang semasa menyalin. Guna butang salin pada kotak kod. |
| Terlalu besar | Hadnya 30 fail, 200 KB setiap satu dan 1 MB keseluruhan |

Jika tema baharu akan menyebabkan sesetengah halaman kosong, ia disimpan sebagai draf walaupun anda menandakan terbitkan.

## Sambung alat AI luar

Alat seperti Claude Desktop atau Cursor boleh membaca peraturan tema dan menghantar reka bentuk terus ke laman anda.

![Membuat token](images/ms/ai-token.jpg)

1. Di bawah **Sambung Ejen AI Luar (Token API & MCP)**, taip satu label.
2. Dalam **Tema ini sahaja (pilihan)**, senaraikan folder tema yang boleh diubah. Ini lebih selamat daripada membiarkannya kosong.
3. Pilih bila ia tamat. 90 hari ialah pilihan biasa.
4. Jangan tandakan **Benarkan penerbitan dan suntingan tema yang sedang aktif**, kecuali alat itu memang perlu mengubah laman sebenar.
5. Taip kata laluan anda, klik **Jana Token API** dan salin. Token dipaparkan sekali sahaja.
6. Klik **Salin JSON MCP** dan tampal dalam tetapan MCP alat anda.

Alat itu kemudian boleh menyenaraikan tema, membaca peraturan dan menyimpan tema. Ia hanya boleh menerbitkan jika anda membenarkannya. Ia tidak boleh membaca artikel, pesanan atau mesej anda.

Jika token bocor atau tidak digunakan lagi, klik **Batal**. Token terus tidak berfungsi. Menukar kata laluan juga membatalkan token anda.

### Untuk pembangun

Hantar token sebagai `Authorization: Bearer TOKEN_ANDA`. Hadnya 30 permintaan seminit.

| Permintaan | Fungsinya |
| --- | --- |
| `GET /api/ai/v1/theme-spec` | Peraturan tema penuh, dalam JSON |
| `GET /api/ai/v1/themes` | Senarai tema |
| `GET /api/ai/v1/themes/{slug}` | Baca satu tema |
| `POST /api/ai/v1/themes` | Simpan tema |
| `POST /api/ai/v1/themes/{slug}/publish` | Terbitkan tema |
| `POST /api/ai/v1/mcp` | MCP melalui JSON-RPC 2.0 |

Alat MCP: `get_theme_spec`, `list_themes`, `save_theme`, `publish_theme`.
