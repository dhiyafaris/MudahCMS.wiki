# AI Studio

AI Studio turns a description into a theme or an add-on. Only a Super Admin can open it.

It has two tabs, **AI Theme Studio** and **AI Add-on Studio**, and three ways to work:

| Way | You need | Good for |
| --- | --- | --- |
| [Copy and paste](#copy-and-paste-free) | Any AI chat, free ones included | Trying it out |
| [Your own API key](#use-your-own-api-key) | A key from an AI provider | Doing it often |
| [Connect an outside tool](#connect-an-outside-ai-tool) | A tool that supports MCP or web requests | Developers |

Whichever you choose, the result is scanned before it's installed. PHP and JavaScript are refused.

![AI Studio](images/en/ai-studio.jpg)

## Copy and paste, free

This works with ChatGPT, Gemini, Claude and similar chats.

1. Open **AI Studio** and scroll to **Free Copy-Paste AI Mode (ChatGPT / Gemini / Claude Web)**.
2. Type a folder name, such as `kopi-warm`.
3. Describe the design you want.
4. Click **Copy Full Prompt**. It adds all the rules the AI has to follow.
5. Paste it into your AI chat and send it.
6. When the answer is complete, use the chat's own copy button on the code box.
7. Paste it into **Step 2: Paste AI Theme Output Here**.
8. Leave the publish box unticked, so you can look first.
9. Click **Validate & Import Theme**.

![Copy and paste mode](images/en/ai-prompt.jpg)

The answer must end with `=== END_THEME ===`. If it stops early, ask the chat to "send the whole thing again, shorter, in one code block".

## Use your own API key

1. Under **AI Provider Settings (Encrypted BYOK)**, choose a provider: Google Gemini, OpenAI, Anthropic, OpenRouter, or any service that works like OpenAI's. For that last one, fill in **Custom Endpoint URL (Only for OpenAI-Compatible)** too.
2. Paste your API key. Leave the model as it is, or click **Show available models** to see what your provider offers today and choose one.
3. Click **Save Changes**.
4. Describe your theme and click **Generate & Security-Scan Theme**.
5. Keep the page open. It usually takes under a minute, but can take a few.

AI companies retire old models from time to time. If yours is gone, AI Studio switches to the model Mudah CMS recommends, tries again, saves the change and tells you. This doesn't cover a custom endpoint. If a model stops working there, or the recommended one is gone too, click **Show available models**, choose another and save.

If you change the provider or the custom address, the saved key is removed, so paste the key for the new one.

The key is stored encrypted and never shown again. Your provider may charge for each request, so check their prices. Your description goes to that provider, so leave out private details.

## Look before you publish

Under **Preview & Publish Installed Themes**, click **Preview Live**. Visitors still see your current theme. [Themes](Themes#see-a-theme-before-you-switch) explains how the preview works.

Check these before you publish:

- [ ] Text is easy to read on every background
- [ ] The menu works on a phone
- [ ] A post, a plain page and the shop all look right
- [ ] The contact form is readable

Then click **Publish Live**. To go back, activate your old theme in **Theme Studio**.

## Write a good description

Say who it's for, the mood, the colours and one or two layout wishes. Real details work better than words like "modern" or "beautiful".

### Theme descriptions to copy

**Cafe**

> A warm theme for a neighbourhood kopitiam. Cream background, dark brown text, deep green buttons. Large friendly headings. Rounded cards with a thin border. Menu on one line with the logo on the left.

**Clinic**

> A calm theme for a family clinic. White background, navy text, teal buttons. Plain, easy-to-read type for older visitors. Plenty of space between sections. No dark sections.

**Photographer**

> A dark theme for a wedding photographer. Near-black background, off-white text, muted gold links. Thin header, small menu text, no rounded corners. Pictures should stand out more than text.

**Tuition centre**

> A cheerful theme for a tuition centre. White background, dark blue text, orange buttons. Bold headings and pale yellow cards. It should look tidy to parents, not like a children's game.

**Link-in-bio**

> A theme for a beauty creator's link page. Pale pink background, dark plum text, full pill-shaped buttons. Round profile photo, everything centred, narrow column.

**Community group**

> A plain, trustworthy theme for a residents' association. Off-white background, black text, dark red links. Newspaper-style headings, dates easy to spot, no shadows.

### Improve a theme you already have

This needs an API key. In **Refine Existing Theme (Optional)**, choose the theme to start from, then describe only what should change:

> Keep everything the same, but make the header background dark green with white text, and make buttons square.

The result is saved under the folder name you type. Use a new name to get a separate draft. If you type the name of your live theme, visitors see the change at once, though the old files are kept in [Version history](Version-History). You can start from a built-in theme, but you have to save it under a new name.

## Make an add-on

Open the **AI Add-on Studio** tab. The steps are the same, with one extra choice: **Placement Slot**, which is where it appears. Choose shortcode if you want to place it by hand.

![Add-on prompt](images/en/ai-addon-prompt.jpg)

### Add-on descriptions to copy

**Opening hours**

> A card listing opening hours for each day, with the address below it. Let me edit every line. Use a table that fits on a phone.

**Promo strip**

> A thin strip for the top of the website with one short message and one link. Let me change the text, the link and both colours.

**Trust badges**

> A row of four short points with small icons: halal certified, free delivery in Klang Valley, cash on delivery, family business since 1998. Let me edit each one. Two per row on a phone.

**Price list**

> A two-column price list for a hair salon. I'll type one item per line, with the name and price separated by a | sign.

**Location card**

> A card with the shop name, address, parking notes and a button that opens Google Maps. Let me edit all of it.

The box **Enable this add-on immediately after passing security checks** is ticked to begin with, so the add-on goes live as soon as it's imported. Untick it if you want to look at the settings first, then turn the add-on on under **Add-ons**.

### What an add-on can't do

It can't have JavaScript, so there are no countdown timers, pop-ups that open by themselves, live chat or calculators. It can't save information or connect to other services. Things that open and close can be made with plain HTML, so an FAQ or a drop-down works.

## If it's refused

The message says which rule was broken. Copy it into your AI chat with:

> Mudah CMS refused this. Fix the problem below and send the complete code again in one block.

| Message is about | Usual cause |
| --- | --- |
| PHP or Blade | The AI wrote code for another system. Ask for plain templates. |
| JavaScript or `onclick` | Ask for CSS only |
| Missing files or slots | The answer was cut short |
| Not valid JSON | Something was lost in copying. Use the copy button on the code box. |
| Too large | The limit is 30 files, 200 KB each and 1 MB in total |

If a new theme would leave some pages empty, it's kept as a draft even if you ticked publish.

## Connect an outside AI tool

Tools such as Claude Desktop or Cursor can read your theme rules and send designs straight to your site.

![Making a token](images/en/ai-token.jpg)

1. Under **Connect External AI Agents (Scoped API Tokens & MCP)**, type a label.
2. In **Only these themes (optional)**, list the theme folders it may change. This is safer than leaving it blank.
3. Choose when it expires. 90 days is the normal choice.
4. Leave **Allow publishing and editing the live theme** unticked, unless the tool really should change the live site.
5. Type your password, click **Generate API Token** and copy it. It's shown once.
6. Click **Copy MCP JSON** and paste it into your tool's MCP settings.

The tool can then list themes, read the rules and save a theme. It can publish only if you allowed it. It can't read your posts, orders or messages.

If a token leaks or you stop using it, click **Revoke**. It stops working immediately. Changing your password cancels your tokens too.

### For developers

Send the token as `Authorization: Bearer YOUR_TOKEN`. The limit is 30 requests a minute.

| Request | What it does |
| --- | --- |
| `GET /api/ai/v1/theme-spec` | The full theme rules, as JSON |
| `GET /api/ai/v1/themes` | List themes |
| `GET /api/ai/v1/themes/{slug}` | Read one theme |
| `POST /api/ai/v1/themes` | Save a theme |
| `POST /api/ai/v1/themes/{slug}/publish` | Make it live |
| `POST /api/ai/v1/mcp` | MCP over JSON-RPC 2.0 |

MCP tools: `get_theme_spec`, `list_themes`, `save_theme`, `publish_theme`.
