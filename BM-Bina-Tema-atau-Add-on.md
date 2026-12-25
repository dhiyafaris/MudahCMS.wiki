# Bina tema atau add-on sendiri

Untuk mereka yang tahu sedikit HTML dan CSS. Jika tidak, cuba [Studio AI](BM-Studio-AI).

## Add-on dalam lima minit

Add-on ialah satu folder dengan tiga fail. Contoh ini memaparkan waktu operasi.

`addon.json`

```json
{
  "name": "Opening Hours",
  "version": "1.0.0",
  "author": "Your name",
  "description": "A card with opening hours.",
  "slots": ["shortcode"],
  "settings": {
    "heading": {
      "label": "Heading",
      "type": "text",
      "default": "Opening hours"
    },
    "hours": {
      "label": "Hours, one per line (Day | Time)",
      "type": "repeater",
      "default": "Monday to Friday | 8am to 5pm\nSaturday | 8am to 1pm\nSunday | Closed"
    },
    "show_whatsapp": {
      "label": "Show WhatsApp link",
      "type": "toggle",
      "default": "1"
    }
  }
}
```

`template.html`

```html
<section class="addon-opening-hours">
    <h2>{{ config.heading }}</h2>
    <dl>
        {{#each lists.hours}}
            <div>
                <dt>{{ title }}</dt>
                <dd>{{ body }}</dd>
            </div>
        {{/each}}
    </dl>
    {{#if config.show_whatsapp}}
        {{#if site.whatsapp_url}}
            <a href="{{ site.whatsapp_url }}">Ask us on WhatsApp</a>
        {{/if}}
    {{/if}}
</section>
```

`style.css`

```css
.addon-opening-hours {
    max-width: 420px;
    padding: 24px;
    border: 1px solid currentColor;
    border-radius: 12px;
}
.addon-opening-hours dl { margin: 0 0 16px; }
.addon-opening-hours dl div { display: flex; justify-content: space-between; gap: 16px; padding: 6px 0; }
.addon-opening-hours dd { margin: 0; }
```

Letak ketiga-tiga fail dalam folder bernama `opening-hours`, zip folder itu, dan muat naik di bawah **Add-on**, dalam **Muat Naik Add-on (.zip)**. Hidupkannya, kemudian taip `[addon:opening-hours]` dalam halaman.

Anda juga boleh membuatnya dalam panel admin. Guna **Cipta Rangka Add-on Baru**, kemudian klik **Kod**.

### Jenis tetapan

| Jenis | Apa yang klien nampak |
| --- | --- |
| `text` | Satu baris |
| `textarea` | Beberapa baris |
| `color` | Pemilih warna |
| `url` | Pautan |
| `toggle` | Hidup atau mati |
| `repeater` | Senarai, satu item setiap baris, dalam bentuk `Tajuk \| Teks`. Baca dengan `lists.your_key`, yang memberi `title` dan `body`. |

Jenis lain dibaca dengan `config.your_key`. Anda juga boleh guna `site.title`, `site.phone`, `site.whatsapp`, `site.whatsapp_url` dan `site.email`.

### Slot

`shortcode`, `body_start`, `footer_top`, `body_end` dan `head_end`. [Add-on](BM-Add-on#di-mana-add-on-muncul) menunjukkan tempat setiap satu.

Mulakan nama class dengan sesuatu yang unik, seperti `addon-opening-hours`, supaya gaya anda tidak mengubah bahagian lain di laman.

## Tema

### Mula daripada salinan

Menyalin tema terbina lebih cepat daripada mula kosong. Guna **Studio Tema**, atau terminal:

```bash
php artisan cms:make-theme client-acme --name="Acme" --from=starter
```

Failnya boleh disunting dalam **Studio Tema**, atau di komputer anda dan dimuat naik sebagai ZIP.

### Fail-failnya

```
client-acme/
  theme.json
  templates/
    layout.html
    home.html
    posts-index.html
    post-show.html
    page-show.html
  assets/
    css/style.css
```

`layout.html` memegang header, footer dan semua yang mengelilingi halaman. `home.html` dipaparkan apabila tiada laman utama diterbitkan dalam pembina. `posts-index.html` ialah senarai artikel, `post-show.html` satu artikel, dan `page-show.html` satu halaman biasa.

Gambar, fon dan fail JavaScript boleh diletak dalam `assets`. Tema buatan AI tidak boleh ada JavaScript, tetapi tema anda sendiri boleh.

### theme.json

```json
{
  "name": "Acme",
  "version": "1.0.0",
  "author": "Your name",
  "description": "A theme for Acme.",
  "tokens": {
    "accent_color": { "label": "Accent colour", "type": "color", "css_var": "--theme-accent", "default": "#1d4ed8" },
    "bg_color": { "label": "Background", "type": "color", "css_var": "--theme-bg", "default": "#ffffff" },
    "tint_color": { "label": "Section tint", "type": "color", "css_var": "--theme-tint", "default": "#f1f5f9" },
    "text_color": { "label": "Text", "type": "color", "css_var": "--theme-text", "default": "#0f172a" }
  },
  "presets": {
    "night": {
      "label": "Night",
      "tokens": { "accent_color": "#38bdf8", "bg_color": "#0b1120", "tint_color": "#111c33", "text_color": "#f8fafc" }
    }
  }
}
```

Setiap token menjadi medan dalam **Reka Bentuk & Warna** dan satu pemboleh ubah CSS. Seksyen Pembina Halaman menggunakan empat ini, jadi kekalkan namanya.

### layout.html

Lima slot ini mesti ada. Tanpanya, laman kehilangan kandungan, add-on atau gayanya.

```html
<!DOCTYPE html>
<html lang="{{ locale }}">
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>{{ meta_title }}</title>
    <meta name="description" content="{{ meta_description }}">
    <link rel="stylesheet" href="{{ theme_asset('css/style.css') }}">
    {{{ slot.head }}}
</head>
<body>
{{{ slot.body_start }}}

{{#if show_header}}
<header class="site-header">
    <a href="{{ routes.home }}">{{ site.title }}</a>
    <nav>
        {{#each nav_pages}}
            <a href="{{ url }}">{{ title }}</a>
        {{/each}}
        {{#if show_blog_in_nav}}
            <a href="{{ routes.news }}">{{ site.blog_label }}</a>
        {{/if}}
    </nav>
</header>
{{/if}}

<main>{{{ slot.content }}}</main>

{{#if show_footer}}
{{{ slot.footer_top }}}
<footer class="site-footer">
    <p>&copy; {{ year }} {{ site.title }}</p>
</footer>
{{/if}}

{{{ slot.body_end }}}
</body>
</html>
```

`show_header` dan `show_footer` membolehkan Pembina Halaman menyembunyikannya pada satu halaman.

### Tag templat

| Tag | Fungsinya |
| --- | --- |
| `{{ site.title }}` | Mencetak nilai dengan selamat |
| `{{{ post.body }}}` | Mencetak HTML. Hanya untuk slot, `post.body`, `page.body` dan `pagination`. |
| `{{#if x}} ... {{else}} ... {{/if}}` | Memaparkan sesuatu jika `x` ada nilai |
| `{{#unless x}} ... {{/unless}}` | Sebaliknya |
| `{{#each posts}} ... {{else}} ... {{/each}}` | Mengulang untuk setiap item. Bahagian `else` dipaparkan apabila tiada item. |
| `{{ @index }}`, `{{ @number }}`, `{{ @first }}`, `{{ @last }}` | Kedudukan dalam gelung. `@index` bermula dengan 0 dan `@number` dengan 1. |

| Pembantu | Fungsinya |
| --- | --- |
| `{{ theme_asset('css/style.css') }}` | Alamat fail dalam `assets` |
| `{{ lang('cms.front.read_more') }}` | Label dalam bahasa laman |
| `{{{ addon('contact-form') }}}` | Meletakkan add-on |

### Apa yang boleh digunakan setiap templat

| Templat | Nilai |
| --- | --- |
| Semua | `site.*`, `nav_pages`, `routes.home`, `routes.news`, `year`, `locale`, `is_home`, `is_news`, `can_edit`, `meta_title`, `meta_description` |
| `home.html` | `latest_posts`, `bio_links`, `gallery_items` dan `products`. Setiap satu kosong jika modulnya dimatikan. |
| `posts-index.html` | `posts`, `pagination`, `post_categories`, `selected_category`, `search_query` |
| `post-show.html` | `post.title`, `post.body`, `post.featured_image`, `post.published_date`, `post.author_name`, `post.category`, `related_posts` |
| `page-show.html` | `page.title`, `page.body`, `page.featured_image` |

Senarai hanya berfungsi dalam templatnya sendiri. Contohnya, `posts` kosong di laman utama.

Untuk senarai penuh, hantar permintaan ke `/api/ai/v1/theme-spec` dengan [token](BM-Studio-AI#untuk-pembangun).

### Peraturan

- Jangan guna PHP. Fail yang ada PHP ditolak.
- Jangan guna `onclick` dan yang seumpamanya dalam templat, kerana pelayar menyekatnya. Letak kod anda dalam fail di `assets/js`.
- Jangan guna skrip dari laman lain. Simpan salinannya dalam `assets/js`.
- Dalam add-on, letak `{{ nilai }}` dalam teks atau di dalam tanda petikan atribut sahaja, seperti `href="{{ site.whatsapp_url }}"`. Nilai tidak boleh menjadi sebahagian nama tag atau nama atribut, dan nilai `{{{ mentah }}}` tidak boleh berada di dalam tag.
- Jangan taip alamat laman anda sendiri. Guna `routes.home`, `routes.news` dan nilai `url`, supaya pautan berfungsi dalam subfolder dan selepas nama blog ditukar.
- Tetapkan warna teks dan latar bersama-sama, supaya add-on masih boleh dibaca pada tema gelap.

### Bungkus

Zip folder tema dan muat naik dalam **Studio Tema**. Tema diperiksa dahulu, dan masalahnya disenaraikan mengikut fail.

Guna nama folder sendiri. `starter`, `editorial`, `storefront` dan `showcase` milik tema terbina.

## Kongsi hasil anda

Untuk mencadangkan tema, add-on atau pembaikan bagi Mudah CMS sendiri, baca [CONTRIBUTING.md](https://github.com/dhiyafaris/MudahCMS/blob/main/CONTRIBUTING.md).
