# Troubleshooting and FAQ

## Something looks wrong

Try these first. They fix most problems.

1. Refresh the page, or open it in a private window.
2. Check that you saved, and that the page is **Published**.
3. In **System & Backup**, click **Clear All Caches Now**.

## The site won't open

| What you see | What to do |
| --- | --- |
| **500 error** | Check that PHP is 8.3 or newer in cPanel. Then open `storage/logs/laravel.log` in File Manager. The newest error is near the end. |
| **`Failed to open required 'vendor/autoload.php'`** | The wrong ZIP was used. Download the one from [Releases](https://github.com/dhiyafaris/MudahCMS/releases). |
| **"readonly database"** | Set the `database` folder to 755 and `database/database.sqlite` to 644 or 664. |
| **Page has no styling** | The `.htaccess` file may be missing. Turn on **Show Hidden Files** in File Manager and check. |
| **"Updating" page won't go away** | See [Updates and Undo](Updates-and-Undo#stuck-on-updating). |
| **403 on every page** | Check the folder permissions. Folders should be 755 and files 644. |
| **The PHP version changed back after an update** | In cPanel's MultiPHP Manager, choose 8.3 and click **Apply**. |

## Signing in

| Problem | What to do |
| --- | --- |
| Forgot the password, lost the phone or forgot the address | See [Locked out](Security-and-Passwords#locked-out) |
| "Too many failed attempts" | Wait 15 minutes |
| `/admin` says not found | The sign-in address was changed. Ask your Super Admin. |
| "This page timed out" | The page was open too long. Go back, copy what you typed, then refresh and try again. |
| No **Forgot password?** link | The site's email is off, or its address isn't set in `.env`. **Site Settings** shows the line to add. See [email](Settings-and-Alerts#email). |

## Content

### My change isn't showing

See the three steps at the top. If you use Cloudflare or another cache, clear that too.

### "Someone else saved this while you had it open"

Another person saved the same thing after you opened it. Yours isn't saved yet. Click save again to replace theirs, or copy your text and reload to see their version. See [When two people edit the same page](Dashboard-and-Saving#when-two-people-edit-the-same-page).

### The Page Builder says I've been signed out

Keep the page open, because your changes are still on it. Sign in again in a new tab, come back and save.

### My new page or home page doesn't show for visitors

It's still a draft. Open it in the Page Builder, tick **Live** and save.

### A section is missing from the page

Its module is probably off. Products, gallery, bio links and news each need their module on, in **Site Settings**.

### A scheduled post didn't appear

Check the time zone in **Site Settings**, and that its status is **Published**, not **Draft**.

### A picture won't upload

It has to be JPG, PNG, WebP or GIF, and 5 MB or less. iPhone HEIC photos need converting to JPG first. If smaller ones fail too, raise the upload limit in cPanel's PHP settings.

### A video doesn't play

Only YouTube and Vimeo work. Check that the video isn't private.

### The contact form isn't showing

Turn on **Contact & Lead Form** under **Add-ons**.

### The WhatsApp button is missing or wrong

Check the number in **Site Settings**. It should look like `60123456789`. Then check that **Floating WhatsApp Button** is on under **Add-ons**, and look at the menu settings on the **Pages** screen.

### I deleted a page by accident

Version history can't bring it back. A Super Admin can restore a [backup](Backups-and-Restore) from before, but everything added since will be lost.

## Shop

### Customers can't order

No payment method is ready. Add a WhatsApp number, or your bank details, in **Site Settings**.

### An order was cancelled by itself

It wasn't paid in time. Set it back to **Confirmed** if the customer still wants it, or change the number of hours in **Site Settings**.

### The stock number is wrong

Cancelled orders put stock back, and deleted unpaid ones do too. Edit the product and type the correct number.

### No alert for a new order

Send a test from [notifications](Settings-and-Alerts), and check that **New Shop Orders** is ticked.

## Themes, add-ons and AI

### A theme or add-on was refused

The message says which file and why. See [AI Studio](AI-Studio#if-its-refused).

### An add-on disappeared after updating to 1.1.8

Version 1.1.8 checks add-ons more strictly, and one that breaks a rule doesn't load. The three built-in ones aren't affected. Ask whoever made it to follow the [rules for templates](Make-a-Theme-or-Add-on#rules), then upload it again.

### "Not every file could be saved, so nothing was installed"

The disk is full or a folder can't be written to. The theme or add-on you had before is unchanged. Free some space in your hosting, check that the `themes` and `addons` folders are set to 755, then try again.

### The design broke after I changed a theme

In **Theme Studio**, activate a built-in theme to get the site working. Then fix your copy.

### AI Studio says the request failed

Check the API key, and that your account with the provider has credit. If the model name was retired, choose a newer one.

## Backups

### The last daily backup failed

Your disk is probably full. Free some space, then click **Save backup now** in **System & Backup**. The reason is in `storage/logs/laravel.log`.

## Questions

### Is it really free?

Yes, including for client work. You pay only for hosting and your domain. AI providers may charge you if you use your own key.

### Can I charge clients for sites I build with it?

Yes.

### Can I take out the Mudah CMS name?

In the client's admin menu, yes. See [Adding clients](Adding-Clients#put-your-own-name-on-it). Your website's footer shows your own text.

### Can I run several sites on one hosting account?

Yes. Install it once for each, in its own domain or subdomain folder.

### Can I install it in a folder, such as `yourdomain.com/web`?

Yes. Extract the ZIP into that folder and open that address.

### Can customers pay by card or FPX?

Not directly. You can put a payment link from another service on a button.

### Can the website be in two languages?

Each site has one language for its menus and labels. You can write pages in any language, and make a separate page for each one.

### Can I move from WordPress?

There's no import tool. Copy the text and pictures across, and keep the same page addresses where you can.

### How many visitors can it handle?

It depends on your hosting. SQLite suits small and medium sites. For a very busy shop or news site, use something built for that.

### Is it good for Google?

Each page and post has a search title and description, and the site makes its own `sitemap.xml` and `robots.txt`. Add your sitemap address, `yourdomain.com/sitemap.xml`, to Google Search Console. Good content does the rest.

### Do I need a cookie banner?

The visitor statistics don't use cookies. The site sets one for forms and checkout to work. Fonts you pick from Google Fonts load from Google. If you add videos or other outside content, check the rules for your country.

## Rescue commands

Open **Terminal** in cPanel, go to your site folder, then run what you need:

| Command | What it does |
| --- | --- |
| `php artisan cms:reset-password you@example.com` | Sets a new password |
| `php artisan cms:reset-2fa you@example.com` | Turns off two-factor sign-in for that account |
| `php artisan cms:reset-admin-path` | Puts the sign-in address back to `/admin` |
| `php artisan cms:rotate-key` | Gives the site a new secret key |
| `php artisan optimize:clear` | Clears saved copies of pages and settings |

## Ask for help

Open an [issue on GitHub](https://github.com/dhiyafaris/MudahCMS/issues) with:

- Your Mudah CMS version, shown at the bottom of the admin area for a Super Admin
- Your PHP version, shown in **System & Backup**
- What you did, what you expected and what happened
- The error from `storage/logs/laravel.log`, if there is one

Remove passwords, emails and customer details before you post.
