# LE SEO

![LE SEO console overview: counters for published URLs, descriptions and findings, the pages to look at first, top 404 pages, busiest redirects and data freshness (lab copy, invented data)](assets/le-seo-overview.png)

> **About the screenshots:** they come from a lab copy filled with invented data, because the real data is private. The plugin itself is fully working and deployed: it runs all of these jobs on [logicencoder.com](https://logicencoder.com/).

LE SEO is a WordPress plugin that does the SEO work of a whole site in one place: page titles and descriptions, robots and canonical tags, Open Graph and JSON-LD, redirects and a 404 monitor, XML sitemaps, `llms.txt`, a default share image and an analytics consent bar. Its admin console shows what search engines and AI assistants actually see, with Google Search Console and Bing numbers, a scheduled crawl of every page and a list of findings to fix. It is built for the owner of one WordPress site, [Logic Encoder](https://logicencoder.com/), who wants those jobs and their evidence in a single plugin that is theirs.

## Tech stack

| Layer | Technologies |
|---|---|
| Application | PHP 8.1+, WordPress (admin menu page, REST API, post editor metabox) |
| Storage | WordPress database tables created with `dbDelta`, plus plugin options |
| Console | JavaScript single page built from one JSON payload, CSS, vendored Inter and JetBrains Mono fonts |
| Data collection | Python workers that read Google Search Console, Bing Webmaster Tools and URL Inspection and crawl the site, and push the rows to key-protected REST routes |
| Images | PHP GD (share cards, 1200 by 630) |
| Machine-readable output | JSON-LD, Open Graph, Twitter cards, XML sitemaps, `llms.txt`, IndexNow |

## Console with a header for every question

The console is a single admin page with a left menu of thirteen views: **Overview**, **Titles & descriptions**, **Redirects**, **404 monitor**, **Content**, **Search**, **AI traffic**, **Checks**, **Schema**, **Images**, **Sitemaps**, **Data sources** and **Settings**. Most menu entries carry a badge with the number of open findings. **Overview** puts six counters on top (published URLs, own descriptions, pages with meta issues, redirects, 404 URLs and worker data freshness) and below them a ranked list of what to look at first, findings grouped by type, the most requested 404 pages, the busiest redirects and the age of every data feed. The page loads once and then builds every view in the browser from that data, so switching views needs no further request.

## Fix titles and descriptions page by page

![LE SEO Titles and descriptions view: every published URL with its type, description source, length, title and findings such as too short, duplicate and no description (lab copy, invented data)](assets/le-seo-titles.png)

**Titles & descriptions** lists every published post and page with the origin of its meta description (**Own**, **Excerpt**, **Template** or **Auto**), its length against a 50 to 160 character range and the full text. It flags a missing, too short, too long or duplicated description, a title over 60 characters and a `noindex` robots setting, and filters the list by each finding. The head tags themselves (title, description, robots, canonical and prev/next links) are printed by the plugin, and the post editor gets a metabox for the SEO title, description, focus keyword, robots and canonical URL. For category and tag archives with no text of their own the plugin writes a description from real data, the article count and the newest title, and a hand-written text always wins.

## Redirect old addresses and watch the 404s

![LE SEO Redirects view: the new rule form with match type, code and note, and rules with 301, 302 and 410 codes, hit counts, last hit and status](assets/le-seo-redirects.png)

**Redirects** holds rules in the site's own table. A rule matches an exact path, a path prefix on whole segments or a regular expression, and answers 301, 302, 307, 410 or 451; the 410 and 451 rules take no target. Each rule counts its hits and last hit, can be disabled instead of deleted and carries a note. Rules start in **shadow** mode, where the plugin only records what it would have served next to what was served, and **Go live** switches serving to the plugin, with a way back. Existing Rank Math redirects can be imported in one click.

![LE SEO 404 monitor: requested addresses that do not exist, with kind, code, hits, last visit and a button that turns the suggested page into a 301 redirect (lab copy, invented data)](assets/le-seo-404-monitor.png)

**404 monitor** logs every URL that answered 404 or 410 with hits, first and last seen, a bot or human flag and the last referrer, but no IP address and no full user agent. Rows are kept 30 days, a flood of new paths is capped at 5,000 rows, and each URL is classed as a **Page**, an **Asset** or a **Probe** so vulnerability scanners do not hide the broken links people actually followed. For a page the console suggests the one clear matching slug and turns it into a 301 rule in one click.

## Find weak spots in the content itself

![LE SEO Content view: pages with inbound and outbound internal links, external links, images and images without alt text, with filters for orphans and dead ends](assets/le-seo-content.png)

**Content** reads the saved content of every published page and counts internal links in and out, external links and images with and without alt text. It names the orphan pages that no other page links to, the dead ends with no link out and the images missing an alt attribute, and a panel proposes pages to link an orphan from. This replaces the link counter that Rank Math offered, and it works with or without Rank Math.

## Read Google and Bing side by side

![LE SEO Search view: Google and Bing clicks, impressions and position with daily charts, pages and queries losing traffic, and top pages and queries per engine](assets/le-seo-search.png)

**Search** shows Google Search Console and Bing Webmaster numbers for 7, 28 or 90 days, with change against the previous window of the same length. Daily impressions or clicks are charted per engine, and the tables list top pages and top queries with clicks, impressions, click-through rate and average position, weighted by impressions. Pages and queries that lost clicks compared with the previous window are listed separately, so a drop shows up as a row to open. Each engine's window ends on its own newest day, because Google data lags about two days and Bing page and query rows arrive in weekly buckets.

## See visits that AI assistants send

![LE SEO AI traffic view: visits per assistant for 7, 28 and 90 days, a daily chart and the landing pages with the assistants that sent each one](assets/le-seo-ai-traffic.png)

**AI traffic** counts real, non-bot visits whose referrer is ChatGPT, Perplexity, Gemini, Copilot, Claude or another assistant, or whose landing URL carries the `utm_source` that the assistant adds to its links. It charts visits per day for 90 days and lists the landing pages with a split by assistant and the date of the last visit. Only the engine, the day and the landing path are read; no IP or visitor record leaves the query. AI crawler hits are not part of this view.

## Check every page the way Google does

![LE SEO Checks view: one row per crawled page with problems such as alt missing, same title, no description, canonical, H1, orphan, not indexed, plus impressions, clicks, position, inbound links and index verdict](assets/le-seo-checks.png)

**Checks** takes the scheduled crawl of every sitemap URL and joins it with Search Console totals, inbound links and the URL Inspection verdict. A page is flagged for a status other than 200, a missing or repeated title, no description, a canonical that is not the page's own address, anything other than one H1, images without alt, duplicated or invalid structured data, no inbound links, a post without an author, a click-through rate far below what the site's own pages get at the same position, and a page that is not indexed. The view lists, as a panel, the common scores that it does not use on purpose (keyword density, readability, word count, title and description length) with the reason.

**Schema** narrows this to structured data printed twice, once by the plugin and once by a template or the theme. For a duplicate type on a post or page one click drops the plugin's copy, the choice is listed and can be undone, and only the plugin's own graph changes.

## Control sitemaps, share images and AI files

**Sitemaps** shows the sitemaps being served, with the number of URLs in each, and a list of posts and pages kept out of them by ID; excluding a page drops it from the sitemap but does not set `noindex`. The plugin serves the WordPress core sitemaps with its own hygiene rules and can serve one `/sitemap_index.xml` that lists every sub-sitemap.

![LE SEO Images view: live preview of a share card beside its text fields and sliders for the colour glows, angle and dot grid (lab copy, invented data)](assets/le-seo-images.png)

**Images** builds the cover card used as the share image: logo, font, title place, link and colour bar are fixed, and the background has sliders for two colour glows (colour, strength, size, position), stretch, angle and dot grid, with **Theme random**, **Random** and **Default** buttons. A card can be downloaded, saved to Media or set as the featured image of a post. Pages without an image of their own get an automatic 1200 by 630 card as `og:image` and `twitter:image`.

**Data sources** lists every feed the workers push (site audit, Bing, Search Console, index status, page snapshots) with the time of the last delivery, the row count and a fresh or stale state, and shows the ingest address and whether the API key is set.

## Switch features on one at a time

**Settings** is a list of fifteen switches, each marked with its risk: titles, descriptions, robots and canonical; sitemaps; one sitemap index; JSON-LD and Open Graph; page schema types; default share image; app pages that keep their own head; category descriptions from real data; a live figure in app descriptions; the `llms.txt` generator; redirects; the 404 monitor; IndexNow; the analytics consent bar; and breadcrumbs, which is shown locked. Every switch is off after activation and each change asks for confirmation, is written to a change log that shows who switched what and when, and refreshes only the pages that the feature prints into, never the whole page cache. `llms.txt` is written from the live applications, guides and public pages, rewritten after a publish, and never replaced by a file with too few links. The consent bar keeps Google Analytics in denied mode until the visitor chooses and remembers the choice in a first-party cookie.

---

Private code: [le-seo-plugin](https://github.com/logicencoder/le-seo-plugin)

See [REPOS.md](REPOS.md) for related repositories.

**[Logic Encoder](https://logicencoder.com)** · [GitHub](https://github.com/logicencoder) · [Contact](https://logicencoder.com/contact/)
