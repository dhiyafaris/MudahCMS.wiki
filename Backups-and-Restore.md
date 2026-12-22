# Backups and restore

Only a Super Admin can do this. Everything is in **System & Backup**.

## Two kinds of backup

| | What's in it | Use it for |
| --- | --- | --- |
| **Database backup** (`.sqlite`) | Pages, posts, products, orders, messages, users and settings | Undoing a bad change |
| **Full backup** (`.zip`) | All of that, plus uploaded images, your themes and add-ons, and the `.env` file | Moving hosts, or recovering a lost site |

## Turn on daily backups

1. In **System & Backup**, find **Saved Backups on the Server**.
2. Tick **Make a backup automatically every day (no cron needed)**.
3. Click **Save Changes**.

![Saved backups](images/en/backups.jpg)

It runs when someone who's signed in opens the dashboard, once a day at most. If nobody signs in that day, there's no backup for that day. The last 7 daily backups and the last 10 you made yourself are kept.

Before a big change, click **Save backup now** to make one yourself.

If the last daily backup failed, **System & Backup** says so. This is usually a full disk. Free some space in your hosting, then click **Save backup now**. A copy that didn't finish is thrown away, so it never sits in the list looking like a good one.

These copies sit on the same server as the site. If the hosting is lost, they're lost too, so also download a copy now and then.

## Download a full backup

1. In **System & Backup**, find **Full backup**.
2. Type your password and click **Download full backup**.
3. Save the file on your computer or in private cloud storage.

> A full backup has your site's secret key and your customers' details in it. Don't email it or put it in a shared folder.

**When:** before every update, before big changes, and at least once a month. Weekly is better for a busy shop.

## Restore

Restoring replaces all content with the backup. Orders, messages and posts added since then are gone.

1. If the site is busy, export new orders first. See [Products and orders](Products-and-Orders#export).
2. Go to **Restore a Backup**.
3. Choose a saved backup, or upload a `.sqlite` file of up to 200 MB. Your host's upload limit may be lower. If you only have a full backup, unzip it and use `database/database.sqlite` from inside.
4. Type your password and click **Restore**.
5. Everyone is signed out. Sign in with the password you had when the backup was made.

A safety copy of the current data is saved first. It's listed as **Before restore**, so you can go back.

If the backup can't be brought up to date with your version of Mudah CMS, the site is put back as it was and a message tells you. If that fails too, the message names the safety copy to restore.

If only one page is wrong, use [Version history](Version-History) instead.

## Rebuild a site from a full backup

For a new host, or a site that's been lost:

1. Install the same version of Mudah CMS on the new hosting. See [Install on cPanel](Install-on-cPanel). Stop before opening the site in a browser.
2. In File Manager, upload the full backup ZIP into the site folder and extract it there. Say yes to replacing files.
3. Turn on **Show Hidden Files** and check that `.env` is there and has the date of the backup. Then delete the ZIP and `RESTORE.txt`.
4. If the domain has changed, open `.env` and correct `APP_URL`.
5. Open the site and sign in with the address, email and password the old site had.
6. In **System & Backup**, click **Clear All Caches Now**.

The `.env` file matters. Without the same key, saved email passwords and authenticator codes can't be read.

## "Different security key"

This message means the backup came from another site, or from before the site's key was changed, and someone in it uses an authenticator app. Restoring would lock them out. Restore the matching `.env` as well, as in the steps above.

## Check your backups

A backup you've never tested might not work. Twice a year, try restoring one on [your own computer](Try-on-Your-Computer).
