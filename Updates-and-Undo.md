# Updates and Undo

Updates fix bugs and security problems. Install them soon after they come out, at a quiet time of day.

Your content, images, settings, and your own themes and add-ons are kept.

## Update with one click

For sites on version 1.1.4 or newer.

1. Open **System & Backup**. **Software updates** says when there's a new version. The site also checks about once a day by itself and shows a notice on the dashboard. If alerts are set up, you get one message for each new version. You can also click **Check now**.
2. Click **See what's new** to read about it.
3. **Step 1: Download a full backup.** Type your password and click **Download full backup**. Save the file on your computer.
4. **Step 2: Update.** Within 30 minutes, tick **I have saved the full backup on my computer.**, type your password again and click the update button.
5. Keep the page open. It takes about a minute, and visitors see an "Updating" page.

![The update screen](images/en/update.jpg)

The site checks that the download is genuine before using it. If it isn't, the download is deleted and nothing changes. If the new version doesn't start properly, the old one is put back by itself.

If you made a theme in a folder called `editorial`, `storefront` or `showcase`, it's kept under a new name, such as `editorial-custom`, because those names now belong to built-in themes. If it was live, it stays live and keeps its colours.

Afterwards, look at your home page, one post, the shop and the contact form.

## Undo an update

If something looks wrong after an update, go to **Undo last update** in the same place, type your password and click **Undo update**. You can undo only the latest update, and only until you start the next one.

Anything added or changed since the update is lost, including new orders, posts and settings. If you've had orders, export them first.

You stay signed in, and a message such as "Back on Mudah CMS 1.1.6." tells you it worked.

If the undo stops part-way, open `/admin/system` in the same browser and click **Undo update** again. It carries on from where it stopped.

If you see **Finish putting the old version back**, some files couldn't be restored. Free some disk space or ask your host to check the folder permissions, then click **Try again**. You can't start a new update until this is done.

## Stuck on "Updating"

This can happen if the browser was closed too early.

1. Open `/admin/system` in the same browser. If you changed the sign-in address, use it in place of `admin`.
2. Click **Continue the update**. It finishes, or puts the old version back.

If you can't get in from that browser, delete these two files in cPanel's File Manager. After that, sign in, open **System & Backup** and click **Continue the update**. The two files are:

- `storage/framework/down`
- `storage/framework/maintenance.php`

## Update by hand

Use this if the update screen says one-click isn't possible on your server, or if you're on an older version.

1. In **System & Backup**, download a backup.
2. If you made a theme in a folder called `editorial`, `storefront` or `showcase`, rename that folder first, for example to `editorial-custom`. Those names now belong to built-in themes, and your files would be overwritten.
3. From [Releases](https://github.com/dhiyafaris/MudahCMS/releases), download the file ending in **`-upgrade.zip`**.

   > Don't use the other ZIP. It's for new sites, and it would replace your database with an empty one.

4. In File Manager, upload it to your site folder and extract it there. Say yes to replacing files. Then delete the ZIP.
5. In **System & Backup**, click **Run Database Updates**.
6. Click **Clear All Caches Now**.
7. If you set the PHP version in cPanel's MultiPHP Manager, open it and click **Apply** again. The ZIP replaces the file that holds that setting.
8. If you renamed a theme in step 2 and it was live, activate it again in **Theme Studio** and set its colours again.

Undo isn't available for updates done by hand. Use your backup.

If a full backup or a one-click update stops with an error on version 1.1.7 or older, your host may have switched off some PHP functions. Update by hand once. From version 1.1.8, one-click updates work on those hosts too.

## Coming from 1.1.2 or older

Version 1.1.3 changed several security rules. Read [Upgrading to v1.1.3](https://github.com/dhiyafaris/MudahCMS/blob/main/docs/CPANEL-INSTALL.md#upgrading-to-v113-read-first) before you start.

## If you changed the program files

Updates replace them. Keep your changes in your own theme or add-on, where updates don't reach.
