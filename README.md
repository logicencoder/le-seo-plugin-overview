# LE SEO

![LE SEO console overview: counters for published URLs, descriptions and findings, the pages to look at first, top 404 pages, busiest redirects and data freshness (lab copy, invented data)](assets/le-seo-overview.png)

This is my SEO testing stuff, on my own site.

LE SEO is a WordPress plugin that does the SEO work of a whole site in one place: page titles and descriptions, robots and canonical tags, Open Graph and JSON-LD, redirects and a 404 monitor, XML sitemaps, `llms.txt`, a default share image and an analytics consent bar. In its admin console you see what search engines and AI assistants actually see, with Google Search Console and Bing numbers, a scheduled crawl of every page and a list of findings to fix. It is built for the owner of one WordPress site, [Logic Encoder](https://logicencoder.com/).

> **About the screenshots:** they come from a lab copy filled with invented data, because the real data is private. The plugin itself is fully working and deployed: it runs all of these jobs on [logicencoder.com](https://logicencoder.com/).

## Tech stack

| Layer | Technologies |
|---|---|
| Application | PHP 8.1+, WordPress |
| Storage | WordPress database |
| Console | JavaScript, CSS, Inter and JetBrains Mono fonts |
| Data collection | Python, Google Search Console, Bing Webmaster Tools, URL Inspection |
| Images | PHP GD (share cards, 1200 by 630) |
| Machine-readable output | JSON-LD, Open Graph, Twitter cards, XML sitemaps, `llms.txt`, IndexNow |

## Console and overview

The console is one admin page with thirteen views in the left menu: **Overview**, **Titles & descriptions**, **Redirects**, **404 monitor**, **Content**, **Search**, **AI traffic**, **Checks**, **Schema**, **Images**, **Sitemaps**, **Data sources** and **Settings**. Most of them carry a badge with the number of open findings, so you see from the menu where the work is.

**Overview** has a ranked list of what to look at first. Above it are six counters: published URLs, own descriptions, pages with meta issues, redirects, 404 URLs and how fresh the data is. Below are the findings grouped by type, the 404 pages people ask for most, the busiest redirects and the age of every data feed.

## Titles and descriptions

![LE SEO Titles and descriptions view: every published URL with its type, description source, length, title and findings such as too short, duplicate and no description (lab copy, invented data)](assets/le-seo-titles.png)

**Titles & descriptions** goes through every published post and page. For each one you read the full text of the meta description, where it came from (**Own**, **Excerpt**, **Template** or **Auto**) and how long it is. It flags a description that is missing, too short, too long or used twice, a title that is too long and a page that is set to stay out of Google. You can filter by one finding.

The plugin takes care of the title, description, robots, canonical and the prev/next links of every page. In the post editor you get a box for the SEO title, description, focus keyword, robots and canonical URL. Category and tag archives often have no text of their own, so the plugin writes a description for them from what is really there. When you write one by hand, yours always wins.

## Redirects and 404 monitor

![LE SEO Redirects view: the new rule form with match type, code and note, and rules with 301, 302 and 410 codes, hit counts, last hit and status](assets/le-seo-redirects.png)

In **Redirects** you make a rule for an exact path, for a path prefix on whole segments or for a regular expression, and it answers 301, 302, 307, 410 or 451; the 410 and 451 rules take no target. Each rule counts its hits and its last hit, has a note, and can be turned off without deleting it.

The rules can be tried out first and switched on when everything looks right. Existing Rank Math redirects are imported in one click.

![LE SEO 404 monitor: requested addresses that do not exist, with kind, code, hits, last visit and a button that turns the suggested page into a 301 redirect (lab copy, invented data)](assets/le-seo-404-monitor.png)

**404 monitor** remembers every URL that answered 404 or 410: hits, first and last seen, bot or human, and the last referrer.

Most 404s come from vulnerability scanners. Each URL is therefore classed as a **Page**, an **Asset** or a **Probe**, so they don't hide the broken links that people actually followed. When there is one clear matching slug for a missing page, the console suggests it and one click makes it a 301 rule.

## Content and internal links

![LE SEO Content view: pages with inbound and outbound internal links, external links, images and images without alt text, with filters for orphans and dead ends](assets/le-seo-content.png)

**Content** goes through every published page and counts internal links in and out, external links, and images with and without alt text. It names the orphans that no other page links to, the dead ends with no link out and the images without an alt attribute. For an orphan, a panel proposes pages to link it from.

This took the place of the link counter that Rank Math offered, and it works with or without Rank Math.

## Google and Bing search data

![LE SEO Search view: Google and Bing clicks, impressions and position with daily charts, pages and queries losing traffic, and top pages and queries per engine](assets/le-seo-search.png)

**Search** puts the numbers of Google Search Console and Bing Webmaster next to each other, for 7, 28 or 90 days, with the change against the window before. Impressions or clicks are charted by day for each engine. The tables have the top pages and top queries with clicks, impressions, click-through rate and average position, weighted by impressions.

Pages and queries that lost clicks have their own list.

## Visits from AI assistants

![LE SEO AI traffic view: visits per assistant for 7, 28 and 90 days, a daily chart and the landing pages with the assistants that sent each one](assets/le-seo-ai-traffic.png)

**AI traffic** counts the real, non-bot visits that came from ChatGPT, Perplexity, Gemini, Copilot, Claude or another assistant. You get the visits per day for 90 days and the pages where people landed, split by assistant, with the date of the last visit.

The crawlers of the AI companies are something else and are not counted here.

## Page checks and structured data

![LE SEO Checks view: one row per crawled page with problems such as alt missing, same title, no description, canonical, H1, orphan, not indexed, plus impressions, clicks, position, inbound links and index verdict](assets/le-seo-checks.png)

**Checks** takes the scheduled crawl of every sitemap URL and puts it together with the Search Console totals, the inbound links and the URL Inspection verdict. A page is flagged when it has:

- a status other than 200, or it is not indexed
- a missing or repeated title, or no description
- a canonical that is not its own address
- anything other than one H1
- images without alt
- duplicated or invalid structured data
- no inbound links
- a post without an author
- a click-through rate far below what the site's own pages get at the same position

Some common scores are left out on purpose: keyword density, readability, word count, title and description length. A panel in the view lists them with the reason.

**Schema** looks only at structured data that is printed twice, once by the plugin and once by a template or the theme. One click drops the plugin's copy of that type on a post or page. You can undo it at any time.

## Sitemaps and share images

**Sitemaps** has the sitemaps being served and the number of URLs in each. You can keep posts and pages out of them by ID, and one `/sitemap_index.xml` can list them all.

![LE SEO Images view: live preview of a share card beside its text fields and sliders for the colour glows, angle and dot grid (lab copy, invented data)](assets/le-seo-images.png)

When somebody shares your page, a picture goes with it. In **Images** you make that card. The logo, font, place of the title, link and colour bar are fixed, and the background is yours: sliders for two colour glows (colour, strength, size, position), stretch, angle and dot grid, and the buttons **Theme random**, **Random** and **Default**. Then you download the card, save it to Media or set it as the featured image of a post. A page without an image of its own gets an automatic 1200 by 630 card as `og:image` and `twitter:image`.

**Data sources** tells you how old the numbers are: site audit, Bing, Search Console, index status and page snapshots, each with the time of the last update and a fresh or stale state.

## Settings

Every part can be switched on and off on its own in **Settings**, so the plugin can take over a site step by step:

- titles, descriptions, robots and canonical
- sitemaps, and one sitemap index
- JSON-LD and Open Graph, and page schema types
- default share image
- app pages that keep their own head
- category descriptions from real data, and a live figure in app descriptions
- the `llms.txt` generator
- redirects and the 404 monitor
- IndexNow
- the analytics consent bar
- breadcrumbs

`llms.txt` tells AI assistants what is on the site. It lists the live applications, the guides and the public pages, and it stays current when something new is published. The consent bar asks the visitor about Google Analytics once and remembers the answer.

---

Private code: [le-seo-plugin](https://github.com/logicencoder/le-seo-plugin)

See [REPOS.md](REPOS.md) for related repositories.

**[Logic Encoder](https://logicencoder.com)** · [GitHub](https://github.com/logicencoder) · [Contact](https://logicencoder.com/contact/)
