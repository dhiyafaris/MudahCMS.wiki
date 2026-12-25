# Settings and commands reference

## Limits

| What | Limit |
| --- | --- |
| Picture upload | 5 MB each, 20 at a time |
| Picture types | JPG, PNG, WebP, GIF |
| Sections on a page | 50 |
| Items in one section, such as cards or questions | 24 |
| Saved versions per item | 20 |
| Social links | 20 |
| Post summary | 600 characters |
| Category name | 80 characters |
| Alt text | 255 characters |
| Products in one order | 50 different ones, 99 of each |
| Unpaid orders from one visitor | 10 in two hours |
| Highest price | 999,999.99 |
| Saved backups | 7 daily, 10 manual, 3 from before a restore |
| Backup file to restore | 200 MB |
| Theme ZIP | 10 MB |
| Add-on ZIP | 5 MB |
| Inside either ZIP | 120 files, 15 MB unpacked |
| AI-made theme | 30 files, 200 KB each, 1 MB in total |
| Products or photos shown at once in a section | 60, then **Load more** |
| Security log | Shows the newest 60 events. Keeps 200, plus 100 from people who aren't signed in. |

## Time limits

| What | How long |
| --- | --- |
| Sign-in blocked after 5 wrong passwords | 15 minutes |
| Sign-in blocked after 5 wrong 2FA codes | 10 minutes |
| Password boxes inside the admin locked after 5 wrong passwords | 15 minutes |
| Update button after a full backup | 30 minutes |
| Unpaid order is cancelled | 48 hours, can be changed |
| Order with a payment being checked | Three times as long |
| Customer's order link | 90 days |
| AI token | 30 days, 90 days, 1 year, or never |

## Addresses

| Address | What it is |
| --- | --- |
| `/admin` | Admin area, unless you changed it |
| `/news` | Blog, unless you renamed it |
| `/sitemap.xml` | List of pages for search engines |
| `/robots.txt` | Rules for search engines |
| `/install` | Setup form. It stops working after setup. |

## Jump links in the Page Builder

`#contact`, `#features`, `#pricing`, `#shop-catalog`

## Shortcodes

| Code | Shows |
| --- | --- |
| `[addon:contact-form]` | The contact form |
| `[addon:folder-name]` | Any add-on that's turned on |

## Commands

Run these from the site folder.

| Command | What it does |
| --- | --- |
| `php artisan cms:install` | Sets up the site from the terminal |
| `php artisan cms:make-theme my-theme` | Copies a theme to start your own |
| `php artisan cms:make-addon my-addon` | Makes a new add-on |
| `php artisan cms:package-cpanel` | Makes a ZIP to upload to cPanel |
| `php artisan cms:reset-password EMAIL` | Sets a new password |
| `php artisan cms:reset-2fa EMAIL` | Turns off two-factor sign-in for one account |
| `php artisan cms:reset-admin-path` | Puts the sign-in address back to `/admin`, unless `.env` has `MUDAH_ADMIN_PATH` |
| `php artisan cms:rotate-key` | Makes a new secret key and re-encrypts saved passwords |

### Options

**`cms:install`**

| Option | Value |
| --- | --- |
| `--mode` | `business`, `landing`, `link-in-bio`, `gallery`, `ecommerce` or `blog` |
| `--locale` | `en` or `ms` |
| `--title`, `--tagline`, `--whatsapp` | Site details |
| `--admin-name`, `--admin-email`, `--admin-password` | Your account |
| `--no-demo` | Leaves out sample content |
| `--force` | Runs setup again. Read the warning below. |

> `--force` replaces your home page with a starter layout, switches to the starter theme, and overwrites the site title, tagline, WhatsApp number, search details and currency. Version history can't bring the home page back. Your other pages, posts, products and orders stay. Back up first, and don't use it to fix a login. Use `cms:reset-password` for that.

**`cms:make-theme`**: `--name="Display name"` and `--from=starter`

**`cms:make-addon`**: `--name="Display name"` and `--slot=shortcode`

**`cms:package-cpanel`**: `--output=path` and `--upgrade`, which makes a ZIP without your data. Without `--upgrade` it refuses if the site already has users.

**`cms:rotate-key`**: old backups can't be restored afterwards if someone uses an authenticator app. The command saves a new backup for you.

## Settings in `.env`

Most people never need to open this file. Keep it private.

| Line | What it does |
| --- | --- |
| `APP_URL` | Your site's address, used in emails and links |
| `APP_KEY` | The secret key. Never share it or change it by hand. |
| `MUDAH_ADMIN_PATH` | Fixes the sign-in address, for example `admin` |
| `TRUSTED_PROXIES` | Set to `cloudflare` if the site is behind Cloudflare |

After changing it, click **Clear All Caches Now** in **System & Backup**.

## Where things are kept

| Folder or file | What's in it | Replaced by updates? |
| --- | --- | --- |
| `database/database.sqlite` | All content | No |
| `public/uploads` | Pictures | No |
| `.env` | Settings and the secret key | No |
| `themes/your-theme` | Your own themes | No |
| `addons/your-addon` | Your own add-ons | No |
| `themes/starter`, `editorial`, `storefront`, `showcase` | Built-in themes | Yes |
| `addons/announcement-bar`, `contact-form`, `whatsapp-float` | Built-in add-ons | Yes |
| `storage/logs/laravel.log` | Error log | No |
| `app`, `resources`, `vendor` | The program | Yes |

## Files that make up a theme or add-on

See [Make your own theme or add-on](Make-a-Theme-or-Add-on).
