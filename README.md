# WordPress SEO Launch Checklist

A practical, tool-free checklist for checking a WordPress site before launch or after a redesign. Each item says **what to check**, **how to check it in under a minute**, and **what "good" looks like**.

Maintained by [Pallas Digi](https://pallasdigi.com/en/). Free to use, copy and adapt (MIT licence).

---

## 1. Indexing

| # | Check | How | Good |
|---|---|---|---|
| 1.1 | Search engines are allowed | WordPress → Settings → Reading → "Discourage search engines" | **Unticked** |
| 1.2 | robots.txt does not block the site | Open `yoursite.com/robots.txt` | No `Disallow: /` for `User-agent: *` |
| 1.3 | Sitemap exists | Open `yoursite.com/sitemap_index.xml` or `/wp-sitemap.xml` | Loads, lists posts, pages and products |
| 1.4 | Sitemap is submitted | Google Search Console → Sitemaps | Status "Success" |
| 1.5 | No accidental `noindex` | View source of the home page, search `noindex` | Not present on pages you want found |
| 1.6 | Thin archive pages are handled | Open `/?author=1`, `/tag/…`, attachment pages | Redirected or `noindex` if they add no value |

## 2. URLs and redirects

| # | Check | How | Good |
|---|---|---|---|
| 2.1 | One canonical host | Open `http://`, `https://`, `www.` and non-`www.` versions | All 301 to one version |
| 2.2 | Readable permalinks | Settings → Permalinks | "Post name" or a custom structure without dates for evergreen content |
| 2.3 | Old URLs redirect after a redesign | Export old URLs, test a sample | 301 to the closest matching new page, not to the home page |
| 2.4 | No redirect chains | Test 5 redirected URLs | One hop only |
| 2.5 | Canonical tag is correct | View source, search `rel="canonical"` | Points to the page itself (or its preferred version) |

## 3. Titles, descriptions and headings

| # | Check | How | Good |
|---|---|---|---|
| 3.1 | Every indexable page has a unique title | SEO plugin overview, or crawl with a free crawler | No duplicates, roughly 50–60 characters |
| 3.2 | Meta descriptions written for people | Read 5 key pages | Says what the page offers and why to click; no keyword lists |
| 3.3 | One H1 per page | Browser dev tools → search `<h1` | Exactly one, describing the page |
| 3.4 | Logical heading order | Skim H2/H3 | Headings work as a table of contents |

## 4. Speed and mobile

| # | Check | How | Good |
|---|---|---|---|
| 4.1 | Core Web Vitals | PageSpeed Insights, "field data" section | LCP < 2.5 s, INP < 200 ms, CLS < 0.1 (when field data exists) |
| 4.2 | Images are sized and compressed | Check the largest image on key pages | WebP/AVIF, not wider than displayed size |
| 4.3 | Caching is on | Response headers or your host's panel | Page cache enabled for logged-out visitors |
| 4.4 | Plugins are lean | Plugins list | Nothing inactive "just in case"; no two plugins doing the same job |
| 4.5 | Usable on a phone | Open on a real phone | No horizontal scrolling, tap targets big enough, text readable |

## 5. Structured data

| # | Check | How | Good |
|---|---|---|---|
| 5.1 | Organization data | Rich Results Test or Schema validator on the home page | Name, logo, URL, and `sameAs` links to your real profiles |
| 5.2 | Page-type data matches content | Test a product, article or local page | Product, Article or LocalBusiness data matches what's visible on the page |
| 5.3 | No markup for things not on the page | Compare markup to visible content | Every value in the markup can be seen by a visitor |

## 6. Content and internal links

| # | Check | How | Good |
|---|---|---|---|
| 6.1 | Key pages are linked from the menu or home page | Click from the home page | Reachable within 2–3 clicks |
| 6.2 | No orphan pages | Compare sitemap against crawl | Every important page has at least one internal link |
| 6.3 | Descriptive anchor text | Read internal links | "WordPress care plans", not "click here" |
| 6.4 | No broken links | Free crawler or a broken-link checker | Zero 404s from internal links |
| 6.5 | Contact details are consistent | Footer, contact page, Google Business Profile | Same name, phone and address everywhere |

## 7. Security and trust

| # | Check | How | Good |
|---|---|---|---|
| 7.1 | HTTPS everywhere | Padlock, mixed-content warnings in the console | No warnings |
| 7.2 | WordPress, theme and plugins updated | Dashboard → Updates | Nothing pending |
| 7.3 | Backups exist and restore | Your backup tool | Recent off-site backup, restore tested at least once |
| 7.4 | User enumeration is limited | Open `/?author=1` and `/wp-json/wp/v2/users` | No usernames exposed |
| 7.5 | Privacy policy and terms | Footer | Present and linked |

## 8. Measurement

| # | Check | How | Good |
|---|---|---|---|
| 8.1 | Search Console verified | search.google.com/search-console | Domain property verified |
| 8.2 | Bing Webmaster Tools | bing.com/webmasters (can import from Search Console) | Verified, sitemap submitted |
| 8.3 | Analytics records visits | Real-time report while you browse | Your visit appears |
| 8.4 | Conversions are tracked | Submit a test form or order | Shows as a conversion/key event |

---

## How to use this list

1. Copy it into an issue, a spreadsheet or a doc.
2. Work top to bottom: indexing problems make everything else irrelevant.
3. Fix what's red, then re-check after the next deploy.

Want someone to run it for you and send a prioritized fix list? See [Pallas Digi's website audit](https://pallasdigi.com/en/services/website-audit).

## Contributing

Suggestions and corrections are welcome via issues or pull requests. Please keep items checkable in a minute or two without paid tools.

## Licence

MIT
