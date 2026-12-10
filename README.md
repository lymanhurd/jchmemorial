# johncoolidgehurd.com

A memorial site for John Coolidge Hurd, served by GitHub Pages at
[johncoolidgehurd.com](https://johncoolidgehurd.com).

It is a plain static site with no build step: whatever is in `main` is what the site shows,
usually within a minute or two of a push.

## Files

| File | What it is |
| --- | --- |
| `index.html` | The page itself: his life, his work and photos. Placeholders are marked `[like this]`. |
| `style.css` | Colors, fonts and layout. The colors are at the top. |
| `photos/` | Put images here. `portrait.jpg` is the round photo at the top; other photos fill the gallery. Each needs alt text (see [Accessibility](#accessibility)). |
| `CNAME` | Tells GitHub Pages the site's domain. Leave it as is. |
| `sitemap.xml` | List of pages for Google. Add a `<url>` block when a section becomes its own page. |
| `robots.txt` | Lets search engines crawl everything and points them to the sitemap. |
| `.nojekyll` | Tells GitHub to serve the files as they are. Leave it as is. |

## Editing

- **On github.com:** open a file, click the pencil icon, edit, and commit. To add photos, open the
  `photos` folder and use **Add file → Upload files**.
- **Locally:** open `index.html` in a browser to preview, then commit and push.

Keep photos to about 1600 pixels wide or smaller so the page loads quickly. A missing photo shows a
quiet "Photo to come" box instead of a broken image.

## Accessibility

The site aims to meet [WCAG 2.1 level AA](https://www.w3.org/WAI/WCAG21/quickref/)
so that everyone, including people who use screen readers, keyboards or zoom, can read it. What is in place:

- `lang="en"` on the page, so screen readers use the right voice.
- A **Skip to main content** link, the first thing the Tab key reaches.
- Landmarks (header, navigation, main, footer) and labelled sections, so screen-reader users can jump
  between parts of the page. Headings run in order: one `h1` (his name), `h2` for each section,
  `h3` inside a section. Keep that order when adding sections.
- A visible outline around links reached with the keyboard.
- Text colors that meet AA contrast against the background. If you change a color at the top of
  `style.css`, check it at <https://webaim.org/resources/contrastchecker/> (at least 4.5:1 for text).
- No smooth scrolling for visitors who have turned on "reduce motion" on their device.
- Text that reflows instead of scrolling sideways at 400% zoom or on a narrow phone.

### Alt text for photos

Every `<img>` needs an `alt` attribute. Screen readers read it aloud in place of the photo, and it shows
if the photo fails to load.

- **Describe what the photo shows,** in one sentence, as you would to someone on the phone: who, doing
  what, where, and anything that matters about the setting. Example:
  `alt="John, smiling, seated at the wheel of a canopied boat at sunset, wearing a baseball cap and a blue shirt, with the lake and wooded hills behind him"`.
- **Don't start with "Photo of" or "Image of".** Screen readers already announce that it is an image.
- **Don't repeat the caption.** The `<figcaption>` is read too, so put the place and date there and the
  visual description in `alt`.
- **Name people only when you know who they are.** Use first names the way the page does ("John",
  "Helen"). For other people, say "a friend", "two grandchildren", and so on, unless the family wants
  them named.
- **Read out any text in the photo that matters,** such as a sign or a book title.
- **Keep it under about 150 characters** where you can. For a photo that needs more, put the extra in
  the caption.
- **Purely decorative images** (a border, a flourish) get an empty `alt=""` so screen readers skip them.
  A photo of John is never decorative.
- **Include `width` and `height`** (the photo's size in pixels) so the page does not jump while it loads.

When you add a photo, copy the template at the bottom of the Photos section in `index.html`.

### Checking

- **Keyboard:** press Tab from the top of the page. The skip link should appear first, then each link
  in order, each with an outline.
- **Screen reader:** VoiceOver on a Mac (Cmd+F5) or iPhone, or the free NVDA on Windows. Listen to the
  photos and check the alt text makes sense without seeing them.
- **Automated:** the free [WAVE](https://wave.webaim.org/) checker, or Lighthouse in Chrome's
  developer tools (Accessibility score).
- **Zoom:** zoom the browser to 400%. Everything should still be readable without sideways scrolling.

## Connecting the domain (Squarespace DNS)

### 1. Turn on GitHub Pages
Repo **Settings → Pages**. Under **Build and deployment**, set **Source** to *Deploy from a branch*,
branch `main`, folder `/ (root)`, and save.

### 2. (Recommended) Verify the domain with GitHub
This stops anyone else from pointing their Pages site at your domain.
GitHub **profile Settings → Pages → Add a domain**, enter `johncoolidgehurd.com`. GitHub shows a TXT
record (host like `_github-pages-challenge-lymanhurd`, plus a value). Add it in Squarespace in step 3,
then come back and click **Verify**.

### 3. Add DNS records in Squarespace
Squarespace **Domains** dashboard → click `johncoolidgehurd.com` → **DNS** → **DNS Settings**.

1. If there is a **Squarespace Defaults** preset block, delete it. Its A records and `www` CNAME point at
   Squarespace and would conflict with GitHub's.
2. Under **Custom records**, click **Add record** for each row below:

| Host | Type | Data |
| --- | --- | --- |
| `@` | A | `185.199.108.153` |
| `@` | A | `185.199.109.153` |
| `@` | A | `185.199.110.153` |
| `@` | A | `185.199.111.153` |
| `@` | AAAA | `2606:50c0:8000::153` |
| `@` | AAAA | `2606:50c0:8001::153` |
| `@` | AAAA | `2606:50c0:8002::153` |
| `@` | AAAA | `2606:50c0:8003::153` |
| `www` | CNAME | `lymanhurd.github.io` |

The AAAA (IPv6) rows are optional but recommended. Leave TTL at its default.

### 4. Set the custom domain and HTTPS
Back in repo **Settings → Pages**:

1. Under **Custom domain**, enter `johncoolidgehurd.com` and click **Save**. (The `CNAME` file already
   says this, so it may be filled in for you.) GitHub runs a DNS check; it can take from a few minutes to
   a few hours for the new records to show up.
2. Once the check passes, tick **Enforce HTTPS**. If the box is greyed out, GitHub is still issuing the
   certificate: wait up to an hour and reload.

Both `johncoolidgehurd.com` and `www.johncoolidgehurd.com` will then open the site.

### Redirects (http → https, www → no www)
GitHub Pages ignores `.htaccess`, so these are handled by settings instead:

- **www → johncoolidgehurd.com (301):** automatic, because `CNAME` holds the bare domain and DNS has the
  `www` CNAME to `lymanhurd.github.io`.
- **http → https (301):** the **Enforce HTTPS** box above.

Check with `curl -sI http://www.johncoolidgehurd.com`: it should answer `301` with
`Location: https://johncoolidgehurd.com/`.

## Search engines

- **Google Search Console:** add `johncoolidgehurd.com` as a *Domain* property at
  <https://search.google.com/search-console>, verify it with the TXT record it gives you (add it in
  Squarespace DNS like the records above), then under **Sitemaps** submit `sitemap.xml`. Use
  **URL Inspection → Request indexing** on the home page to speed up the first crawl.
- **Bing Webmaster Tools** (also feeds DuckDuckGo and Yahoo): <https://www.bing.com/webmasters> can import
  the site straight from Search Console.
- **Links help most.** A link to the site from the Trinity College In Memoriam page, the funeral home
  tribute wall, or family social media posts does more for ranking than anything on the page itself.
- When you add or change a page, update its `<lastmod>` date in `sitemap.xml`. A new page should also get
  its own `<title>`, `<meta name="description">` and `<link rel="canonical">`, copied from `index.html`.

### Checking DNS
From a terminal: `dig johncoolidgehurd.com +short` should list the four `185.199.x.153` addresses, and
`dig www.johncoolidgehurd.com +short` should show `lymanhurd.github.io`.

## Analytics (Umami)

`index.html` loads [Umami](https://umami.is) in its `<head>`. Umami sets no cookies and collects no
personal data, so no cookie banner is needed.

- **Website ID:** in Umami Cloud (<https://cloud.umami.is>) open **Settings → Websites**, click **Edit**
  next to johncoolidgehurd.com, and copy the **Website ID** (a UUID). Paste it into `data-website-id` in
  `index.html`, replacing `REPLACE-WITH-UMAMI-WEBSITE-ID`. The **Tracking code** tab shows the same snippet.
- **New pages:** copy the same `<script defer src="https://cloud.umami.is/script.js" ...>` tag into the
  `<head>` of every new page, with the same website ID.
- `data-domains="johncoolidgehurd.com"` means visits are only counted on the live site, not when you open
  the files locally or on a preview URL. If you self-host Umami, change `src` to your server's `script.js`.
