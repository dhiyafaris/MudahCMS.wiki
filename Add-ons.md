# Add-ons

Add-ons are small extras that appear on the website. They're made of text, HTML and CSS only. They can't run PHP or JavaScript, which keeps the site safe.

## The three built-in add-ons

| Add-on | What it does | Where |
| --- | --- | --- |
| **Announcement Bar** | A strip with a message, such as a holiday notice | Top of every page |
| **Contact & Lead Form** | The contact form | Wherever you place it |
| **Floating WhatsApp Button** | A round WhatsApp button | Bottom corner of every page |

![Installed add-ons](images/en/addons-list.jpg)

## Turn one on and change it

1. Open **Add-ons**.
2. Click **Turn On** or **Turn Off**.
3. Click **Settings** to change its text, colours and links.

Clients can do these three things. Everything below is for a Super Admin.

**Example: a holiday notice.** Turn on **Announcement Bar**, open its settings, and type "Closed 1 to 3 February for Chinese New Year". Turn it off when you're back.

The WhatsApp button only shows if there's a WhatsApp number in **Site Settings**.

## Where an add-on appears

In an add-on's settings, **Display Placement (Where This Add-on Appears)** has these choices:

| Choice | Where it shows |
| --- | --- |
| **Auto-display: Top of Website / Banner (body_start)** | Top of every page |
| **Auto-display: Above Footer (footer_top)** | Just above the footer on every page |
| **Auto-display: Floating / Whole Website (body_end)** | End of every page. Used for floating buttons. |
| **Manual Embed Only: Shortcode [addon:slug] (shortcode)** | Only where you type its code |
| **Advanced: Inside \<head\> Tag (head_end)** | Not visible, and rarely useful, because add-ons can't contain meta, link or script tags |

Pages with a hidden header don't show add-ons from the top of the website, and pages with a hidden footer don't show the ones above the footer. Link-in-bio pages hide both.

For the built-in add-ons, check the placement again after an update, because it goes back to the original.

## Place one by hand

Type its code in a page, a post or a **Rich Text** section:

```
[addon:contact-form]
```

Change `contact-form` to the add-on's folder name. In the text editor you can click **Shortcode** instead. The add-on must be turned on.

## Add more

- **Describe it.** [AI Studio](AI-Studio) can write one from a description.
- **Upload it.** Use **Upload Add-on (.zip)**. A ZIP can be up to 5 MB and may only hold `addon.json`, `template.html` and `style.css`.
- **Write it.** See [Make your own theme or add-on](Make-a-Theme-or-Add-on).

WordPress plugins don't work here.

## Update or remove one

If you upload an add-on that's already installed, you'll see both versions. **Replace and keep the old version** lets you put the old one back with **Restore previous**.

**Delete** removes the add-on and its settings. If you only want to hide it, turn it off.
