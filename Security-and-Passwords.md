# Security and passwords

## Do these first

1. Use a long password that you don't use anywhere else.
2. Turn on two-factor sign-in for every Super Admin.
3. Keep the site [updated](Updates-and-Undo).
4. Keep [backups](Backups-and-Restore) away from the server.

## Change your password

Open **My Account**, type your current password, then the new one twice. It needs at least 8 characters, with letters and numbers, and common passwords are refused. Your other devices are signed out, and AI tools you connected need a new token.

## Two-factor sign-in (2FA)

With 2FA on, signing in takes your password and a 6-digit code. Someone who steals your password still can't get in.

![Two-factor choices](images/en/two-factor.jpg)

### With an app

This is the best choice, because it works without internet or email.

1. Install Google Authenticator, Authy, 1Password or a similar app.
2. Open **My Account** and go to **Two-Factor Authentication (2FA)**.
3. Type your current password and click **Setup Authenticator App**.
4. Scan the QR code with the app.
5. Type the 6 digits and click **Confirm & Enable 2FA**.
6. Copy the 8 recovery codes and keep them somewhere other than your phone.

Each recovery code works once, in place of the 6 digits. Use one if you lose your phone. You can make a new set from the same screen.

### By email or Telegram

**Enable Email OTP** sends the code to your account email. It needs working [site email](Settings-and-Alerts#email). **Enable Telegram OTP** is for Super Admins, and needs Telegram to be set up. Its codes go to the same chat as your alerts, so don't use it if that chat is a group or belongs to a client.

### Require it for everyone

In **Site Settings**, under **Admin Security & Hardening**, tick **Require 2-Factor Authentication (2FA) for all Admin & Editor accounts**. Anyone without it is asked to set it up at their next visit.

## Change the sign-in address

Bots try `/admin` on every website they find. You can move yours:

1. Open **Site Settings** and go to **Admin Security & Hardening**.
2. In **Custom Admin Login URL**, type a private word, such as `portal-studio`. Use 3 to 40 lowercase letters, numbers or hyphens.
3. Save, and bookmark the new address.

![Security settings](images/en/settings-security.jpg)

The old address then shows "not found". Tell your clients about the new one. If you forget it, see [Locked out](#locked-out).

## Wrong passwords

After 5 wrong tries, sign-in is blocked for 15 minutes. With **Send Email / Telegram alert on brute-force login lockout** ticked, an alert goes to the addresses set for [alerts](Settings-and-Alerts). After 5 wrong 2FA codes, the wait is 10 minutes. Typing your password wrong 5 times inside the admin area locks those password boxes for 15 minutes.

If your site is behind Cloudflare, add `TRUSTED_PROXIES=cloudflare` to the `.env` file. Without it, all visitors can look like one person, and one attacker can lock everybody out.

## See where you're signed in

**My Account** lists your **Active Browser Sessions**. Sign out one device, or use **Log Out All Other Devices**. Do this if you lose a phone or laptop. **Log Out All Other Devices** also cancels your AI access tokens.

## Security log

**System & Backup** has a **Security Audit Log** with the newest 60 events: sign-ins, failed tries, changes to users and changes to payment details.

It keeps the last 200 entries. Failed sign-ins and other events from people who aren't signed in are kept separately, up to 100, so an attack can't push out the rest.

![The security log](images/en/audit-log.jpg)

If payment details change and you don't know why, check the bank account number on the site straight away.

## Locked out

**Forgot your password**
- Click **Forgot password?** on the sign-in page, if it's there. It needs site email, and the site's own address in `.env`.
- Or ask another Super Admin to set a new one under **Users**.
- Or use the terminal: `php artisan cms:reset-password you@example.com`

**Lost your 2FA device**
- Type one of your recovery codes instead of the 6 digits.
- Or ask another Super Admin to click **Reset 2FA** on your account. They need to type their own password.
- Or use the terminal: `php artisan cms:reset-2fa you@example.com`

**Forgot the sign-in address**
- In cPanel's File Manager, open `.env`, add the line `MUDAH_ADMIN_PATH=admin` and save. Sign in at `/admin`. While that line is there, the address can't be changed in **Site Settings**.
- Or, if that line isn't in `.env`, use the terminal: `php artisan cms:reset-admin-path`

For the terminal, open **Terminal** in cPanel and go to your site folder first, for example `cd public_html`.

## What's protected already

- Visitors can't open the database, the `.env` file or program files
- Themes and add-ons can't run PHP, and scripts from other websites are blocked
- Text from editors is cleaned before it's shown
- Forms, sign-in and checkout limit how often they can be used
- Saved passwords, tokens and keys are encrypted

Found a security problem? Please don't post it in a public issue. Use [private reporting on GitHub](https://github.com/dhiyafaris/MudahCMS/security).
