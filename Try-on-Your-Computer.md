# Try it on your own computer

This is a good way to learn the system or build a site before paying for hosting. It uses a terminal, but only for a few commands.

## What to install first

- PHP 8.3 or newer, with the extensions listed in [Install on cPanel](Install-on-cPanel#1-check-php)
- [Composer](https://getcomposer.org/)
- [Git](https://git-scm.com/)

On Windows, [Laravel Herd](https://herd.laravel.com/) installs PHP and Composer together. On a Mac you can use Herd or Homebrew.

## Start it

Run these one at a time:

```bash
git clone https://github.com/dhiyafaris/MudahCMS.git
cd MudahCMS
composer run mudah:install
php artisan serve
```

Open `http://127.0.0.1:8000` in your browser. The admin area is at `http://127.0.0.1:8000/admin`.

## Sign in

The local install makes two practice accounts, so you can see both sides:

| Account | Email | Password |
| --- | --- | --- |
| Super Admin | `admin@example.com` | `password` |
| Client | `client@example.com` | `password` |

These accounts are only made on a local copy. Never put a site with these passwords online.

## Start with your own details

To replace the practice accounts and choose a type of site, run:

```bash
php artisan cms:install --force
```

It asks for the website name, the type of site and your account details. Your new account replaces the practice accounts. The home page is replaced too, so do this before you start building.

## Stop and start again

Press `Ctrl` + `C` in the terminal to stop the site. Run `php artisan serve` from the same folder to start it again. Your content is still there.

## Move your local site to hosting

The simplest way is to move the data:

1. Install Mudah CMS on the hosting, using the same version. See [Install on cPanel](Install-on-cPanel).
2. On your local site, delete the practice accounts under **Users** if they're still there. The backup copies every account, so anyone could sign in to your live site with them. Then turn off two-factor sign-in for every account. Those codes only work with the site that made them, and the live site refuses a backup that has them. Then open **System & Backup** and click **Download SQLite Backup**.
3. On the live site, open **System & Backup**, go to **Restore a Backup** and upload that file.
4. Copy everything inside your local `public/uploads` folder into `public/uploads` on the hosting. The backup file doesn't include images.
5. Copy your own themes from the `themes` folder too, if you made any.
6. Sign in again with the account from your local site, type any saved email or Telegram passwords again, and turn two-factor sign-in back on.

Next: [Set up a website from scratch](Set-Up-from-Scratch)
