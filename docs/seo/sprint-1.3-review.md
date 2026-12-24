# Sprint 1.3 — Production consolidation and acceptance

24 December 2026 · main · 2c77e65 · owner approval pending

[Original audit](sprint-1.1-audit.md) · [Implementation review](sprint-1.2-review.md)

## Executive summary

All critical public-page, preferred-origin robots, sitemap, redirect and error handling tests passed. Proceed to Sprint 1.4 Search Console validation after owner approval. One noncritical exception affects robots.txt on alternate origins. The pages.dev deployment remains public with correct production canonicals.

The owner confirmed the deployment revision in Cloudflare. Local HEAD matched. Tests used live HTTP GET requests without authentication, inspecting status, Location, response headers and bodies. Redirect results below use HTTP status to identify actual hops. Deployment metadata and dashboard settings were not independently inspected.

## SEO-203 — Host and redirect acceptance

The owner configured the Cloudflare Single Redirect Rule **WWW to canonical domain** with dynamic destination, status 301 and query preservation enabled.

```text
(http.host eq "www.justinho.sg")
concat("https://justinho.sg", http.request.uri.path)
```

In the tables, apex paths without a host refer to https://justinho.sg. Each final 200 was retrieved directly.

| GET source | Observed path to final response |
|---|---|
| http://justinho.sg/ | 301 → https://justinho.sg/ 200 |
| http://www.justinho.sg/ | 301 → https://justinho.sg/ 200 |
| https://www.justinho.sg/ | 301 → https://justinho.sg/ 200 |
| HTTPS www, all 20 sitemap paths | 301 → same HTTPS apex path 200, including root |
| HTTP apex, HTTP www and HTTPS www with the nested query below | Each 301 → identical path and query on HTTPS apex 200 |
| https://www.justinho.sg/about?ref=1&b=2 | 301 → /about?ref=1&b=2 → 308 → /about/?ref=1&b=2 200 |
| https://www.justinho.sg/edits?ref=1&b=2 | 301 → /edits?ref=1&b=2 → 301 → /portfolio/?ref=1&b=2 200 |
| /stills/?ref=1&b=2 | 301 → /photography/?ref=1&b=2 200 |
| All 19 non-root page paths without final slash | 308 → corresponding slash path 200, including /contact → /contact/ |
| /index.html and /about/index.html | 308 → / and /about/ respectively, both 200 |
| https://www.justinho.sg/sitemap-index.xml | 301 → /sitemap-index.xml 200 |

Nested test path was `/journal/building-within-constraints/?utm_source=sprint13&ref=a%2Fb`. Both parameters remained intact exactly once, including the encoded slash. No loops or redundant hops on normalised page paths. Two-hop combinations above are candidates for optional consolidation. Each currently corrects the hostname first and the path second. No internal page links incur these hops.

### Legacy rules

Both inputs in each row were fetched independently on the HTTPS apex.

| Input A | Input B | Result for each |
|---|---|---|
| /home | /home/ | 301 → / 200 |
| /edits | /edits/ | 301 → /portfolio/ 200 |
| /shoots | /shoots/ | 301 → /portfolio/ 200 |
| /directing | /directing/ | 301 → /portfolio/ 200 |
| /stills | /stills/ | 301 → /photography/ 200 |

## SEO-204 — Robots

**Pass on the preferred origin.** https://justinho.sg/robots.txt returned 200, text/plain with UTF-8, no HTML and exactly one sitemap declaration pointing to https://justinho.sg/sitemap-index.xml. Both wildcard groups allow /. No Googlebot-specific restriction appeared. The Cloudflare managed section retained its search=yes, ai-train=no, use=reference signal and named restrictions including GPTBot, ClaudeBot, Google-Extended and GoogleOther. The observed 32 named agents match the audit inventory. These directives permit Googlebot crawling. Firewall access by verified Googlebot remains unverified.

**Failed universal redirect check, noncritical.** GET /robots.txt on HTTP apex, HTTP www and HTTPS www returned 200 text/plain with a Location header pointing to https://justinho.sg/robots.txt. A 200 does not perform a redirect. These bodies contained managed directives without HTML or a sitemap line. The exception was reproducible on www. It did not occur on any tested www public page. Monitor alternate-origin robots handling separately. The edge processing order is unverified.

## SEO-205 — Site coverage

Both /sitemap-index.xml and /sitemap-0.xml returned 200 application/xml. XML parsing verified the sitemap namespace, index and urlset structures, one child reference and exactly the 20 repository page paths below. No error or legacy entries.

Every path below returned **200 text/html** directly. Each had exactly one canonical equal to https://justinho.sg plus the listed path, with no conflicting canonical header, robots noindex or X-Robots-Tag. Repeating all 20 GETs with the nested test’s tracking query also returned 200 and the same clean canonicals.

```text
/
/about/
/contact/
/journal/
/journal/building-within-constraints/
/journal/it-all-starts-with-writing/
/journal/the-moments-between/
/photography/
/photography/behind-the-scenes/
/photography/jeju-haenyeo/
/photography/touch-rugby/
/portfolio/
/portfolio/baybeats-b-sides/
/portfolio/fairprice-meet-the-fairmily/
/portfolio/income-comeback-workouts/
/portfolio/income-orange-force/
/portfolio/nexgen-surprise/
/portfolio/opening-new-production-facility/
/portfolio/special-olympics-winter-games/
/portfolio/sushiro-all-star/
```

Following the server-rendered anchor graph from / reached 20/20 pages. All 133 internal page anchor occurrences targeted direct 200 paths. Media, external URLs and the Cloudflare email endpoint were excluded from the page count.

### Missing paths and alternate deployment

| GET | Status | Body |
|---|---|---|
| /seo-missing-8dfaacb | 404 | Custom error |
| /journal/missing-2c77e65/ | 404 | Custom error |
| /images/missing-2c77e65.png | 404 | Custom error HTML |
| /missing-2c77e65.css | 404 | Custom error HTML |
| /sitemap.xml | 404 | Custom error |
| /cdn-cgi/l/email-protection | 404 | Cloudflare noindex page, separate from site errors |

All five site errors included “Page not found”, a homepage link, noindex and no ordinary canonical. No homepage fallback occurred.

**Report only.** https://justinho-portfolio.pages.dev served all 20 paths publicly with 200. Each canonical pointed to the corresponding HTTPS production apex URL. No noindex or X-Robots-Tag was observed. This leaves an accessible duplicate host. Google’s chosen canonical is unknown.

## Before and after

| Measure | Sprint 1.1 | Sprint 1.3 |
|---|---|---|
| Sitemap pages returning direct 200 | 20/20 | 20/20 |
| Correct canonicals | 0/20 | 20/20 |
| HTTPS www root and About | 200 duplicate pages | 301 to apex |
| HTTP www root | 301 to HTTPS www | 301 directly to HTTPS apex |
| Non-root internal page destinations needing slash redirects | 19 | 0 |
| Ten legacy forms | 200 homepage | 301 to approved targets |
| Missing test path and /sitemap.xml | 200 homepage | 404 custom error |
| Preferred robots | Homepage HTML, no sitemap | Clean plain text with sitemap |

## Decision and outstanding verification

Passed SEO-203 through SEO-205 for the intended site, with the alternate robots exception documented above. No critical defect remains in the tested set. Results reflect the observed network vantage and time. No changes were made to production or Search Console.

After owner approval, verify the Search Console property, submitted index, last fetch and discovered count. Inspect the homepage, Building Within Constraints, a portfolio project and historical exclusions. Compare user-declared and Google-selected canonicals, test live Googlebot access and track reprocessing against the original 3 indexed and 15 excluded URLs. Reassess alternate-host exposure if Google selects those URLs. Redirect sources and the email protection endpoint need not be indexed.
