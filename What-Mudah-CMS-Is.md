# What Mudah CMS is, and who does what

Mudah CMS is a website system for freelancers, small agencies and small businesses. One install runs one website. That website can be a company site, a landing page, a blog, a small shop, a link-in-bio page, a gallery, or a mix of these.

## What you get

- A [Page Builder](Page-Builder) with 23 kinds of section and ready-made layouts
- [Posts](Posts), [products and orders](Products-and-Orders), a [photo gallery](Build-a-Gallery), [bio links](Build-a-Link-in-Bio-Page) and a [contact form](Messages-and-Forms)
- Four built-in [themes](Themes), plus colour and font settings
- [AI Studio](AI-Studio), which can draft a theme or add-on from a description
- [Backups](Backups-and-Restore), [one-click updates](Updates-and-Undo) and [two-factor sign-in](Security-and-Passwords)
- An admin area in English or Malay

## What it needs

- Web hosting with PHP 8.3 or newer. Most cPanel hosting has this.
- No MySQL. All content sits in one SQLite file inside your site folder.
- No terminal. Installing, updating and backing up all happen in the browser.

## What it doesn't do

- It takes orders, but it doesn't charge cards. Customers order through WhatsApp, or pay by DuitNow QR or bank transfer, and you check the payment yourself.
- It doesn't calculate shipping or tax.
- One install doesn't run several separate websites. Install it once for each site.
- It doesn't run WordPress themes or plugins.
- Visitors can't create accounts. Only your team signs in.

## The two kinds of account

**Super Admin / Developer** is you, the person who builds and looks after the site.

**Client / Editor** is the site owner or their staff. They see a shorter menu and can't reach anything that could break the site.

| | Super Admin | Client / Editor |
| --- | --- | --- |
| Pages, posts, media, products, orders, gallery, bio links | Yes | Yes |
| Form messages and visitor numbers | Yes | Yes |
| Colours, fonts, header and footer | Yes | Yes |
| Business details, social links and SEO defaults | Yes | Yes |
| Payment details for the shop | Yes | Yes (changes are logged) |
| Turn add-ons on or off, change their settings | Yes | Yes |
| Restore an older version of a page or post | Yes | Yes |
| Switch modules on or off | Yes | No |
| Themes, theme code and add-on code | Yes | No |
| AI Studio | Yes | No |
| Users | Yes | No |
| Email and Telegram setup, security settings | Yes | No |
| Backups, updates and restore | Yes | No |

You can also [lock the page structure](Adding-Clients#lock-the-page-structure), so clients can change words and pictures but can't add, delete or move sections.

## Modules

Four parts of the system can be switched on or off in **Site Settings**, under **Active Website Modules**:

- **Online Shop (Products & Orders)**
- **Gallery / Portfolio**
- **Bio Links**
- **Blog & News**

All four start switched on. Turning one off hides it from the menu and the website. Nothing is deleted, so you can turn it back on later.

![The module switches](images/en/settings-modules.jpg)

## Licence

Mudah CMS is free under the Apache License 2.0. You can use it for paid client work and change the code. If you pass the code on to someone else, keep the `LICENSE` and `NOTICE` files with it.

Next: [Install on cPanel](Install-on-cPanel)
