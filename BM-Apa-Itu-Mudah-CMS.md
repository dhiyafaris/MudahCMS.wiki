# Apa itu Mudah CMS, dan siapa buat apa

Mudah CMS ialah sistem laman web untuk freelancer, agensi kecil dan perniagaan kecil. Satu pemasangan untuk satu laman web. Laman itu boleh jadi web syarikat, landing page, blog, kedai kecil, halaman link-in-bio, galeri, atau gabungan semuanya.

## Apa yang anda dapat

- [Pembina Halaman](BM-Pembina-Halaman) dengan 23 jenis seksyen dan susunan siap pakai
- [Artikel](BM-Artikel), [produk dan pesanan](BM-Produk-dan-Pesanan), [galeri foto](BM-Galeri), [pautan bio](BM-Link-in-Bio) dan [borang hubungi](BM-Mesej-dan-Borang)
- Empat [tema](BM-Tema) terbina, serta tetapan warna dan fon
- [Studio AI](BM-Studio-AI) yang boleh membuat draf tema atau add-on daripada penerangan anda
- [Sandaran](BM-Sandaran), [kemas kini satu klik](BM-Kemas-Kini) dan [pengesahan dua faktor](BM-Keselamatan)
- Panel admin dalam Bahasa Melayu atau Inggeris

## Apa yang diperlukan

- Hosting dengan PHP 8.3 atau lebih baharu. Kebanyakan hosting cPanel sudah ada.
- Tidak perlu MySQL. Semua kandungan disimpan dalam satu fail SQLite di folder laman anda.
- Tidak perlu terminal. Pemasangan, kemas kini dan sandaran semuanya dibuat dalam pelayar.

## Apa yang tidak disediakan

- Sistem ini menerima pesanan, tetapi tidak mengecaj kad. Pelanggan menempah melalui WhatsApp, atau bayar dengan DuitNow QR atau pindahan bank, dan anda sendiri yang semak bayaran.
- Tiada kiraan kos penghantaran atau cukai.
- Satu pemasangan tidak boleh menjalankan beberapa laman berasingan. Pasang sekali untuk setiap laman.
- Tema dan plugin WordPress tidak boleh digunakan.
- Pelawat tidak boleh membuka akaun. Hanya pasukan anda yang log masuk.

## Dua jenis akaun

**Super Admin / Pembangun** ialah anda, orang yang membina dan menjaga laman.

**Klien / Editor** ialah pemilik laman atau stafnya. Menu mereka lebih pendek, dan mereka tidak boleh menyentuh perkara yang boleh merosakkan laman.

| | Super Admin | Klien / Editor |
| --- | --- | --- |
| Halaman, artikel, media, produk, pesanan, galeri, pautan bio | Ya | Ya |
| Mesej borang dan bilangan pelawat | Ya | Ya |
| Warna, fon, header dan footer | Ya | Ya |
| Maklumat bisnes, pautan sosial dan SEO asas | Ya | Ya |
| Maklumat bayaran kedai | Ya | Ya (perubahan direkodkan) |
| Hidupkan atau matikan add-on, ubah tetapannya | Ya | Ya |
| Pulihkan versi lama halaman atau artikel | Ya | Ya |
| Hidupkan atau matikan modul | Ya | Tidak |
| Tema, kod tema dan kod add-on | Ya | Tidak |
| Studio AI | Ya | Tidak |
| Pengguna | Ya | Tidak |
| Tetapan emel, Telegram dan keselamatan | Ya | Tidak |
| Sandaran, kemas kini dan pemulihan | Ya | Tidak |

Anda juga boleh [mengunci struktur halaman](BM-Menambah-Klien#kunci-struktur-halaman). Klien masih boleh menukar teks dan gambar, tetapi tidak boleh menambah, memadam atau mengalih seksyen.

## Modul

Empat bahagian sistem boleh dihidupkan atau dimatikan dalam **Tetapan Laman**, di bawah **Modul Laman Web Aktif**:

- **Kedai Online (Produk & Pesanan)**
- **Galeri / Portfolio**
- **Pautan Bio (Link-in-Bio)**
- **Blog & Berita**

Keempat-empatnya aktif pada mulanya. Modul yang dimatikan hilang daripada menu dan laman web. Tiada data dipadam, jadi anda boleh hidupkannya semula bila-bila masa.

![Suis modul](images/ms/settings-modules.jpg)

## Lesen

Mudah CMS percuma di bawah Apache License 2.0. Anda boleh menggunakannya untuk projek klien berbayar dan mengubah kodnya. Jika anda memberikan kod itu kepada orang lain, sertakan fail `LICENSE` dan `NOTICE`.

Seterusnya: [Pasang di cPanel](BM-Pasang-di-cPanel)
