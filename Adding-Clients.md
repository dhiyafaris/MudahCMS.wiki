# Adding clients

Give clients their own account. Don't share yours: a Client / Editor account can't change the theme's code or the system settings, and you can switch it off without changing your own password.

## Create the account

1. Open **Users** and click **Add New User**.
2. Type their name and email.
3. Set **Role** to **Client / Editor**.
4. Type a password twice. It needs at least 8 characters, with letters and numbers.
5. Leave **Account Active (can sign in)** ticked and click **Create**. For a Super Admin account, type your own password as well.

![Adding a user](images/en/user-form.jpg)

No email is sent. Pass on the address, email and password yourself, and send the password separately, for example by phone. Ask them to change it under **My Account** after signing in.

If several people work on the site, make one account each. The history then shows who changed what.

## What a client sees

![A client's dashboard](images/en/client-dashboard.jpg)

They can work with pages, posts, media, products, orders, gallery, bio links, messages, statistics, design, add-on settings, version history and the general site settings.

They don't see **AI Studio**, **Theme Studio**, **Users** or **System & Backup**. In **Site Settings**, the parts for modules, notifications, security and technical settings are hidden too.

[What Mudah CMS is](What-Mudah-CMS-Is#the-two-kinds-of-account) has the full comparison.

## Make their menu shorter

Turn off modules they don't use in **Site Settings**, under **Active Website Modules**. A clinic doesn't need Products, Orders or Bio Links in its menu.

## Lock the page structure

If you'd like clients to change words and photos but leave the layout alone:

1. Open **Site Settings** and go to **Technical Settings (Super Admin Only)**.
2. Tick **Lock Page Section Structure for Client / Editor**.
3. Save.

![Technical settings](images/en/settings-technical.jpg)

| With the lock on, a client can | A client can't |
| --- | --- |
| Change text, links and pictures in a section | Add, delete, copy or move sections |
| Edit posts, products and photos | Change a section's style |
| Restore an older version of the content | Create or delete pages |
| | Change page addresses or the menu |

The lock is for every client account on the site. It covers pages only, so clients can still change **Design & Colors**, the footer and add-on settings. [Version history](Version-History) can undo design changes.

## Put your own name on it

In the same place, type your studio's name in **Client Panel Brand Name (White-Label)**. Clients then see your name instead of "Mudah CMS" in the menu and the built-in guide. Your own screens still say Mudah CMS.

## Choose the admin language

**Admin Interface Language** sets English or Malay for the admin area. It's one setting for the whole site, so everyone sees the same language. It also sets the wording of built-in labels on the website, such as "Read More".

## Handover checklist

**Before**
- [ ] Sample content is gone
- [ ] Contact details, WhatsApp number and bank details are correct
- [ ] A test message and a test order have arrived, then been deleted
- [ ] Alerts go to the client's email or Telegram
- [ ] Modules they don't need are off
- [ ] The structure is locked, if you agreed on that
- [ ] Daily backups are on (they run on days when someone signs in), and you've downloaded a full backup
- [ ] Two-factor sign-in is on for your account

**On the day**
- [ ] The client signs in with their own account, on their own device
- [ ] They change one sentence, one photo and one post while you watch
- [ ] They change their password
- [ ] You send them the [Client tutorial](Client-Tutorial)

**Agree on this in writing**
- [ ] Who pays for the domain and hosting, and when they renew
- [ ] Who does updates and backups
- [ ] What's free to ask for and what costs extra

## Later on

| To do this | Go to |
| --- | --- |
| Set a new password for them | **Users**, **Edit**, type a new password, and yours in **Your Own Password** |
| Help someone who lost their phone | **Users**, **Edit**, **Reset 2FA** |
| Stop someone signing in | **Users**, **Edit**, untick **Account Active (can sign in)** |
| Remove an account | **Users**, **Delete** |
| See who changed something | **Version History**, or **Security Audit Log** in **System & Backup** |

Keep at least one Super Admin account you control. You can't delete your own account or remove your own Super Admin role.
