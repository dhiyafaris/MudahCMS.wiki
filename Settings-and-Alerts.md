# Settings, email and Telegram alerts

## Site settings

![Site Settings](images/en/settings.jpg)

Clients can change the first five groups. The rest are for a Super Admin.

| Group | What's in it |
| --- | --- |
| **General Information** | Title, tagline, time zone, logo, footer note |
| **Contact & WhatsApp** | Phone, WhatsApp, email, address |
| **Social Media Links** | Any number up to 20. The platform is recognised from the address. |
| **Default SEO Metadata** | Title and description for pages that don't have their own |
| **Basic E-Commerce & Checkout Settings** | Currency, payment methods, stock. See [Build an online shop](Build-an-Online-Shop#2-set-up-payment). |
| **Active Website Modules** | Switch parts of the site on or off |
| **Notifications (Email & Telegram Bot)** | Alerts, explained below |
| **Admin Security & Hardening** | See [Security and passwords](Security-and-Passwords) |
| **Technical Settings (Super Admin Only)** | Theme, admin language, your brand name, structure lock |

Type the WhatsApp number with the country code and no plus sign or spaces: `60123456789`.

## Choose what to be told about

Under **Notifications (Email & Telegram Bot)**, tick **New Contact Form messages**, **New Shop Orders**, or both. Messages and orders are always saved on the site, even if an alert fails to send.

![Alert settings](images/en/settings-notifications.jpg)

## Email

Email does more than alerts. **Forgot password?**, customer receipts and email sign-in codes all need it.

### The easy way

1. Set **Email Delivery Method** to **cPanel Auto Mail (Zero SMTP Setup)**.
2. In **Recipient Email(s)**, type who gets the alerts. Separate several with commas. Blank means the contact email above.
3. Click **Save Changes**.
4. Click **Send Test Email**, and check the spam folder as well.

### If emails land in spam or don't arrive

Use a real mailbox to send them:

1. In cPanel, open **Email Accounts** and make one, for example `website@yourdomain.com`.
2. In Mudah CMS, choose **Custom SMTP (cPanel Webmail / Gmail / Brevo)**.
3. Fill in the details:

| Field | Usually |
| --- | --- |
| **SMTP Host** | `mail.yourdomain.com` |
| **SMTP Port** | 465 with SSL, or 587 with TLS |
| **SMTP Username** | The full email address |
| **SMTP Password** | That mailbox's password |
| **From Email Address (Optional)** | The same address as the username |

4. Save, then send a test.

For Gmail, the host is `smtp.gmail.com`, and you need an app password from your Google account. Your normal password won't work.

cPanel's **Email Deliverability** screen shows whether your domain's SPF and DKIM records are right. Fixing those helps keep mail out of spam.

## Telegram

Telegram alerts are free and arrive within seconds.

1. In Telegram, open a chat with **@BotFather** and send `/newbot`. Follow the questions, then copy the token it gives you.
2. Open your new bot and send it `/start`. It can't message you until you do.
3. Open a chat with **@userinfobot** to get your chat ID, which is a number.
4. In Mudah CMS, tick **Enable Telegram Bot alerts** and paste both.
5. Click **Save Changes**, then **Send Test Telegram**.

To alert a team, add the bot to a group and use the group's ID, which starts with `-100`. If you do, don't use Telegram for sign-in codes, because everyone in the group would see them.

Treat the bot token like a password. If it leaks, send `/revoke` to @BotFather and paste the new one.

## Saved passwords

Email passwords and bot tokens are stored encrypted and never shown again. Leave the box blank to keep the saved one. Tick the remove box to delete it.

## If the test fails

| Problem | Try this |
| --- | --- |
| Nothing arrives | Save first. The test uses saved settings. |
| Connection failed | Check the host and port. Some hosts block outside mail servers, so use your own cPanel mailbox. |
| Sign-in failed | Use the full email address, and type the password again |
| Telegram says the chat isn't found | Send `/start` to your bot, then check the ID |
