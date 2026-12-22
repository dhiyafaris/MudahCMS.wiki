# Themes

A theme sets how the whole site looks: the header, footer, fonts, post pages and the style of each section. Your content stays the same when you switch. Only a Super Admin can change the theme.

## The four built-in themes

**Mudah Universal Theme** (`starter`) suits most sites. It has the most layout options.

![Mudah Universal Theme](images/en/theme-starter.jpg)

**Editorial** is for blogs, newsletters and organisations. It's set in a book typeface with dates in the margin.

![Editorial](images/en/theme-editorial.jpg)

**Storefront** is for small shops, cafes and market sellers. Prices look like tags, and an order button is always in reach.

![Storefront](images/en/theme-storefront.jpg)

**Showcase** is for photographers, artists and makers. The menu sits at the side and pictures run edge to edge.

![Showcase](images/en/theme-showcase.jpg)

| Theme | Colour presets |
| --- | --- |
| Mudah Universal Theme | Editorial Minimal, Corporate Modern, Emerald Trust, Warm Artisan, Bold Startup, Midnight Dark |
| Editorial | Paper, White, Night |
| Storefront | Market, Pandan, Night market |
| Showcase | Darkroom, Concrete, White cube |

All four work with every section, the shop, the gallery and link-in-bio pages.

The pictures above show each theme's own home page. If you've published a home page in the [Page Builder](Page-Builder), visitors see that instead, in the theme's style.

## See a theme before you switch

1. Open **AI Studio** and scroll to **Preview & Publish Installed Themes**.
2. Click **Preview Live** beside a theme. Only you see it.
3. Click through the menu to see your other pages in that theme.
4. Use **Exit Preview** at the top to go back, or **Publish This Theme** to switch.

The first page you see is the theme's own home page, not the one you made in the Page Builder. The preview lasts while the bar is at the top. If you type an address yourself, you're back in your current theme.

## Switch themes

1. Open **Theme Studio**.
2. Click **Activate Theme**.
3. Check your home page, a post, the shop and the menu on a phone.

![Installed themes](images/en/themes-list.jpg)

Each theme remembers its own colours. Fonts, layout and the footer are shared by the whole site, so check **Design & Colors** after you switch.

## Change a theme's code

Built-in themes are read-only, so updates can't overwrite your work. Make a copy first:

1. In **Theme Studio**, find **Create New Theme (Duplicate an Existing One)**.
2. Choose the theme to copy, then type a name and a folder name.
3. Click **Create Safe Theme**.
4. Click **Edit Templates / CSS** on your copy.
5. Click **Validate & Save Changes** after editing. Unsafe code is refused with a reason.
6. Activate your copy when it's ready. It starts with the original colours, so set yours again in **Design & Colors**.

![Theme Studio](images/en/themes.jpg)

Each save keeps the version before it, listed under **File Snapshots**.

A copy doesn't receive later improvements to the original. For small changes, colours and fonts in **Design & Colors** may be enough.

## Upload a theme

1. In **Theme Studio**, find **Upload Theme (.zip)**.
2. Choose the ZIP and click **Scan & Install Theme ZIP**.
3. If a theme with the same folder name is installed, you'll see both versions side by side. **Replace and keep the old version** lets you go back with **Restore previous**.

A theme ZIP can be up to 10 MB, with up to 120 files. PHP files are refused.

Only upload themes from people you trust. The scan blocks PHP and unsafe code, but a theme can still show wrong text or links.

## "Some pages will be empty"

This badge means a template is missing the part that shows the content. For example, the post template never prints the article. Open the theme's files, or ask whoever made it to fix the template it names.

## Delete a theme

Click **Delete** beside it. You can't delete the active theme or a built-in one.
