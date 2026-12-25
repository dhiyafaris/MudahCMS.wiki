# Install on cPanel

You need a cPanel login and a domain that already points to the hosting. You won't need a database or a terminal.

## 1. Check PHP

1. In cPanel, open **Select PHP Version** (some hosts call it **MultiPHP Manager**).
2. Choose PHP 8.3 or newer.
3. Under Extensions, make sure these are ticked: `pdo_sqlite`, `sqlite3`, `gd`, `fileinfo`, `mbstring`, `xml`, `openssl` and `zip`.
4. Open **SSL/TLS Status** and check that your domain has a certificate, so the site opens with `https://`.

## 2. Download the right file

1. Go to [Releases](https://github.com/dhiyafaris/MudahCMS/releases).
2. Under the newest version, download `mudah-cms-1.1.8.zip` (the number changes with each version).

> Don't use the green **Code** button on GitHub. That download is missing files the site needs to run.

The file ending in `-upgrade.zip` is only for sites that already run Mudah CMS.

## 3. Upload it

1. In cPanel, open **File Manager** and go into `public_html`. For a subdomain or addon domain, go into that domain's folder.
2. If the folder has a placeholder `index.html`, delete it.
3. Click **Upload** and choose the ZIP.
4. Right-click the ZIP and choose **Extract**.
5. Check that `app`, `public` and the other folders sit directly inside `public_html`, then delete the ZIP.

## 4. Fill in the setup form

Open your domain in the browser. The setup form appears by itself.

![The setup form](images/en/install.jpg)

1. Choose English or Bahasa Melayu.
2. **1. Choose Your Website Concept**: pick the closest match. This decides which sections your home page starts with. You can change everything later.
3. **2. Website Details**: type the website name. Check that **Website Address** is your real domain, because emails and links use it. Add a WhatsApp number with the country code and no plus sign, for example `60123456789`. **Contact Email** is shown to visitors, so leave it blank if you don't want one on the site.
4. **3. Super Admin Account**: type your name, email and a password. The password needs at least 8 characters, with letters and numbers.
5. Leave **Load sample starter content so my website looks ready immediately** ticked if you'd like example content to edit. Untick it to start empty.
6. Click **Complete Setup & Launch Website**.

![Creating your account](images/en/install-account.jpg)

You're now signed in. The setup page locks itself, so nobody else can run it.

## 5. Check that private files are blocked

Open these two addresses, with your own domain. Both should say 403 Forbidden:

- `https://yourdomain.com/.env`
- `https://yourdomain.com/database/database.sqlite`

If either one opens or downloads, take the site offline and ask your host whether `.htaccess` files are allowed. Those files hold your secret key and all your data.

## If the setup form doesn't appear

| What you see | What to do |
| --- | --- |
| "This server is missing something Mudah CMS needs" | The page lists what's missing. If it names an extension, tick it in **Select PHP Version**. If it names a folder, set that folder to 755 in File Manager. Then reload. |
| "Setup needs one more step" | In File Manager, set the permission of `.env` to 644 or 664, then reload. |
| `Failed to open required 'vendor/autoload.php'` | You have the source code download. Use the ZIP from Releases. |
| 500 error | Check that PHP is 8.3 or newer, then see [Troubleshooting](Troubleshooting-and-FAQ). |
| "readonly database" | Set the `database` folder to 755 and `database/database.sqlite` to 644 or 664. |

To see files that start with a dot, such as `.env`, open **Settings** in File Manager and tick **Show Hidden Files**.

Next: [Set up a website from scratch](Set-Up-from-Scratch)
