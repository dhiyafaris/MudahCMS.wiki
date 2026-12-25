# Make your own theme or add-on

For people who know some HTML and CSS. If you don't, try [AI Studio](AI-Studio).

## An add-on in five minutes

An add-on is a folder with three files. This one shows opening hours.

**`addon.json`**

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

**`template.html`**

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

**`style.css`**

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

Put the three files in a folder called `opening-hours`, zip the folder, and upload it under **Add-ons**, in **Upload Add-on (.zip)**. Turn it on, then type `[addon:opening-hours]` in a page.

You can also build it in the admin area. Use **Create New Add-on Blueprint**, then click **Code**.

### Setting types

| Type | What the client sees |
| --- | --- |
| `text` | One line |
| `textarea` | Several lines |
| `color` | A colour picker |
| `url` | A link |
| `toggle` | On or off |
| `repeater` | A list, one item per line, as `Title \| Text`. Read it with `lists.your_key`, which gives `title` and `body`. |

Everything else is read with `config.your_key`. You can also use `site.title`, `site.phone`, `site.whatsapp`, `site.whatsapp_url` and `site.email`.

### Slots

`shortcode`, `body_start`, `footer_top`, `body_end` and `head_end`. [Add-ons](Add-ons#where-an-add-on-appears) shows where each one is.

Start your class names with something unique, such as `addon-opening-hours`, so your styles don't change other parts of the site.

## A theme

### Start from a copy

Duplicating a built-in theme is quicker than starting empty. Use **Theme Studio**, or a terminal:

```bash
php artisan cms:make-theme client-acme --name="Acme" --from=starter
```

You can edit the files in **Theme Studio**, or on your computer and upload a ZIP.

### The files

```
client-acme/
  theme.json
  templates/
    layout.html        header, footer and everything around the page
    home.html          home page, when none is published in the builder
    posts-index.html   the blog list
    post-show.html     one post
    page-show.html     one plain page
  assets/
    css/style.css
```

You can add images, fonts and JavaScript files inside `assets`. AI-made themes can't include JavaScript, but your own can.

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

Each token becomes a field in **Design & Colors** and a CSS variable. Page Builder sections use these four, so keep the names.

### layout.html

These five slots must be there. Without them, the site loses its content, add-ons or styles.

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

`show_header` and `show_footer` let the Page Builder hide them on one page.

### Template tags

| Tag | What it does |
| --- | --- |
| `{{ site.title }}` | Prints a value safely |
| `{{{ post.body }}}` | Prints HTML. Only for slots, `post.body`, `page.body` and `pagination`. |
| `{{#if x}} ... {{else}} ... {{/if}}` | Shows something if `x` has a value |
| `{{#unless x}} ... {{/unless}}` | The opposite |
| `{{#each posts}} ... {{else}} ... {{/each}}` | Repeats for each item. The `else` part shows when there are none. |
| `{{ @index }}`, `{{ @number }}`, `{{ @first }}`, `{{ @last }}` | Position inside a loop. `@index` starts at 0 and `@number` at 1. |

| Helper | What it does |
| --- | --- |
| `{{ theme_asset('css/style.css') }}` | The address of a file in `assets` |
| `{{ lang('cms.front.read_more') }}` | A label in the site's language |
| `{{{ addon('contact-form') }}}` | Places an add-on |

### What each template can use

| Template | Values |
| --- | --- |
| All | `site.*`, `nav_pages`, `routes.home`, `routes.news`, `year`, `locale`, `is_home`, `is_news`, `can_edit`, `meta_title`, `meta_description` |
| `home.html` | `latest_posts`, `bio_links`, `gallery_items` and `products`. Each one is empty if its module is off. |
| `posts-index.html` | `posts`, `pagination`, `post_categories`, `selected_category`, `search_query` |
| `post-show.html` | `post.title`, `post.body`, `post.featured_image`, `post.published_date`, `post.author_name`, `post.category`, `related_posts` |
| `page-show.html` | `page.title`, `page.body`, `page.featured_image` |

A list only works in the template it belongs to. `posts` is empty on the home page, for example.

For the complete list, send a request to `/api/ai/v1/theme-spec` with a [token](AI-Studio#for-developers).

### Rules

- **No PHP.** Files with PHP are refused.
- **No `onclick` or similar in templates.** The browser blocks it. Put your code in a file under `assets/js`.
- **No scripts from other websites.** Save a copy in `assets/js`.
- **In add-ons, keep `{{ values }}` in text or inside an attribute's quotes,** as in `href="{{ site.whatsapp_url }}"`. They can't be part of a tag or attribute name, and `{{{ raw }}}` values can't go inside a tag.
- **Don't type your own site's addresses.** Use `routes.home`, `routes.news` and the `url` values, so links work in a subfolder and after someone renames the blog.
- **Set text and background colours together,** so add-ons stay readable on a dark theme.

### Pack it

Zip the theme folder and upload it in **Theme Studio**. It's checked first, and problems are listed by file.

Use your own folder name. `starter`, `editorial`, `storefront` and `showcase` belong to the built-in themes.

## Share what you make

To suggest a theme, an add-on or a fix for Mudah CMS itself, read [CONTRIBUTING.md](https://github.com/dhiyafaris/MudahCMS/blob/main/CONTRIBUTING.md).
