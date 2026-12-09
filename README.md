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
| `photos/` | Put images here. `portrait.jpg` is the round photo at the top; other photos fill the gallery. |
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
