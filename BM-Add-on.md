# Add-on

Add-on ialah tambahan kecil yang muncul di laman web. Ia dibuat daripada teks, HTML dan CSS sahaja. Add-on tidak boleh menjalankan PHP atau JavaScript, dan itu yang menjaga keselamatan laman.

## Tiga add-on terbina

| Add-on | Fungsinya | Tempat |
| --- | --- | --- |
| **Bar Pengumuman** (Announcement Bar) | Jalur dengan mesej, seperti notis cuti | Atas setiap halaman |
| **Borang Hubungi & Prospek** (Contact & Lead Form) | Borang hubungi | Di mana sahaja anda letak |
| **Butang WhatsApp Terapung** (Floating WhatsApp Button) | Butang WhatsApp bulat | Sudut bawah setiap halaman |

![Add-on yang dipasang](images/ms/addons-list.jpg)

## Hidupkan dan ubah

1. Buka **Add-on**.
2. Klik **Hidupkan** atau **Matikan**.
3. Klik **Tetapan** untuk mengubah teks, warna dan pautannya.

Klien boleh melakukan tiga perkara ini. Yang lain di bawah hanya untuk Super Admin.

Contoh notis cuti: hidupkan **Bar Pengumuman**, buka tetapannya, dan taip "Kami bercuti 1 hingga 3 Februari sempena Tahun Baharu Cina". Matikan apabila anda kembali.

Butang WhatsApp hanya muncul jika ada nombor WhatsApp dalam **Tetapan Laman**.

## Di mana add-on muncul

Dalam tetapan add-on, **Lokasi Paparan (Di Mana Add-on Ini Muncul)** ada pilihan ini:

| Pilihan | Tempat |
| --- | --- |
| **Papar Automatik: Bahagian Atas Web / Banner (body_start)** | Atas setiap halaman |
| **Papar Automatik: Di Atas Footer (footer_top)** | Betul-betul di atas footer pada setiap halaman |
| **Papar Automatik: Terapung / Seluruh Web (body_end)** | Hujung setiap halaman. Untuk butang terapung. |
| **Manual Sahaja: Shortcode [addon:slug] (shortcode)** | Hanya di tempat anda menaip kodnya |
| **Lanjutan: Di Dalam Tag \<head\> (head_end)** | Tidak kelihatan, dan jarang berguna, kerana add-on tidak boleh ada tag meta, link atau script |

Halaman yang headernya disembunyikan tidak memaparkan add-on di bahagian atas web, dan halaman tanpa footer tidak memaparkan add-on di atas footer. Halaman link-in-bio menyembunyikan kedua-duanya.

Untuk add-on terbina, semak semula lokasinya selepas kemas kini, kerana ia kembali kepada asal.

## Letak sendiri

Taip kodnya dalam halaman, artikel atau seksyen **Teks Kaya**:

```
[addon:contact-form]
```

Tukar `contact-form` kepada nama folder add-on. Dalam penyunting teks, anda juga boleh klik **Kod Pendek**. Add-on itu mesti dihidupkan.

## Tambah add-on lain

- [Studio AI](BM-Studio-AI) boleh menulisnya daripada penerangan anda.
- Guna **Muat Naik Add-on (.zip)** jika sudah ada failnya. ZIP boleh mencapai 5 MB dan hanya boleh mengandungi `addon.json`, `template.html` dan `style.css`.
- Untuk menulisnya sendiri, lihat [Bina tema atau add-on sendiri](BM-Bina-Tema-atau-Add-on).

Plugin WordPress tidak boleh digunakan di sini.

## Kemas kini atau buang

Jika anda memuat naik add-on yang sudah dipasang, kedua-dua versi dipaparkan. **Ganti dan simpan versi lama** membolehkan anda kembali dengan **Pulihkan sebelumnya**.

**Padam** membuang add-on berserta tetapannya. Jika hanya mahu menyembunyikannya, matikan sahaja.
