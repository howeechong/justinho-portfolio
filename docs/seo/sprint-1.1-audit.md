# Sprint 1.1 — Technical SEO Audit

24 December 2026 · justinho.sg · justinho-portfolio · main · 8dfaacb

This archive consolidates the owner-reviewed Sprint 1.1 report from the project conversation. All observations describe the pre-remediation site. The audit was read-only. The repository was clean, no build was run and no configuration changed.

## Executive summary

Missing canonicals, two independently accessible hostnames and successful homepage responses on obsolete or arbitrary URLs were the strongest technical explanations for duplicate indexing. The sitemap was current. No site-wide search crawler block was identified. Google’s reasons for excluding individual URLs remained unverified.

## Owner-provided Search Console snapshot

December 2026 included 3 indexed and 15 excluded URLs. Seven were duplicates without a user-selected canonical, four redirected, three were crawled but unindexed and one returned 404. Both hosts appeared among indexed URLs. The last recorded sitemap read was 20 June 2026.

These 18 known URLs cannot be equated with the 20 current sitemap entries. Redirect sources can be expected exclusions. The reported 404 matched a Cloudflare infrastructure endpoint. The three crawled pages require individual inspection before attributing a cause.

## Evidence and recommendations

The audit compared repository source with production HTTP GET responses, headers and server-rendered links across all sitemap URLs, 19 slashless equivalents, both hosts and selected historical and missing paths.

| ID | Severity / priority | Repository and live evidence | Recommended action |
|---|---|---|---|
| SEO-01 | High / P0 | src/layouts/MainLayout.astro and page templates lacked canonicals. None of 20 live pages supplied an HTML or HTTP canonical. | Generate one absolute HTTPS apex self-canonical per public page, matching sitemap paths without queries or fragments. |
| SEO-02 | High / P0 | HTTP upgraded to HTTPS with 301 on each host. Both HTTPS roots returned identical HTML with 200. Both /about/ pages returned 200. The www sitemap index pointed to the apex child. Relative links kept visitors on their entry host. | Permanently consolidate www to justinho.sg, preserving paths and queries. |
| SEO-03 | High / P0 | No root error document, Astro 404 page or public/_redirects. /seo-missing-8dfaacb and /sitemap.xml returned 200 text/html identical to the homepage. | Generate 404.html and verify actual 404 status. Allow /sitemap.xml to return 404 or redirect to the real index. |
| SEO-04 | High correctness risk / P1 | No public/robots.txt or endpoint. Both hosts returned 200 text/plain with managed directives followed by matching homepage HTML. Apex response was 6,501 bytes. No Sitemap line. Wildcard allowed crawling. Google-Extended and GoogleOther restrictions did not explicitly block Googlebot. | Supply plain text with public access and the sitemap index. Preserve managed policy and verify combined output. |
| SEO-05 | Healthy generation / P1 fetch review | Both /sitemap-index.xml and /sitemap-0.xml returned 200 application/xml. The index referenced one child. All 20 entries matched intended pages and returned 200 directly. | Keep generation, check submitted index and last successful read. |
| SEO-06 | Medium / P1 | Five historical routes and their slash variants returned 200 with identical homepage HTML. | Use relevant permanent redirects as detailed below. |
| SEO-07 | Medium / P1 | All 19 slashless non-root page URLs returned 308 to slash variants. /index.html and /about/index.html also normalised correctly. | Link directly to final paths in MainLayout, ProjectCard, journal and portfolio data, homepage, photography listing and detail templates. |
| SEO-08 | Low / P2 | All 20 pages had distinct titles, one H1 each and no detected robots or X-Robots-Tag indexing restriction. Only the three journal articles had individually authored descriptions. | Consider unique descriptions separately for the remaining 17 pages. |
| SEO-09 | Informational / P2 | All pages reachable. Portfolio links to three photography projects whose back-links reach /photography/. | Optional contextual link to the photography listing. |
| SEO-10 | Low / P2 | src/pages/contact.astro uses mailto. Cloudflare rewrote the live anchor to /cdn-cgi/l/email-protection with a fragment. The endpoint returned 404 with noindex, nofollow. | Monitor. Keep out of redirects and sitemap. |

## Historical routes

Both forms of /home should lead to /, /edits to /portfolio/ and /stills to /photography/. The proposed /shoots and /directing destinations were /portfolio/ pending owner confirmation of historical meaning. /contact already returned 308 to /contact/ followed by 200. Avoid redirecting arbitrary missing pages to the homepage.

## Sitemap history and coverage

Commit 8103d02 on 16 June 2026 added the site origin and sitemap integration in astro.config.mjs and updated package.json and package-lock.json. Locked versions were Astro 6.4.6 and @astrojs/sitemap 3.7.3. The sitemap contained one homepage, two informational pages, nine portfolio pages, four photography pages and four journal pages, including /journal/building-within-constraints/. No legacy paths or www URLs appeared. Optional lastmod dates were absent.

## Uncertainties and follow-up

Cloudflare Pages fallback without a top-level 404 document plausibly explained both unmatched paths and HTML appended to managed robots directives. Dashboard configuration and exact production revision were unverified. Review verified Googlebot access, Cloudflare events, Search Console property and submission history, Google-selected canonicals, the seven duplicate examples and the three crawled exclusions. Historical Portfoliobox content and Google logs were unavailable.

## Proposed backlog and acceptance criteria

1. Sprint 1.2 covers SEO-101 through SEO-106. Check all 20 canonical targets against XML, ensure no unintended noindex, preserve rendering, test genuine nested and root 404s, check both forms of each legacy path and eliminate internal redirects.
2. Sprint 1.3 covers SEO-201 through SEO-205. Review Cloudflare rules, consolidate hosts, check HTTPS, paths, queries and loops, inspect managed robots output and repeat live GET tests.
3. Sprint 1.4 covers SEO-301 through SEO-306. Export examples, verify and resubmit the index, inspect representative pages, request indexing where appropriate and monitor changes.
4. Sprint 1.5 covers SEO-401 through SEO-404. Review descriptions, photography discovery and email protection separately.

Success means one preferred origin, 20 direct and self-canonical public pages, no unrelated homepage fallbacks, valid robots and sitemap responses and no unnecessary internal redirects. Google indexing decisions require later observation.

## References

[Cloudflare Pages routing](https://developers.cloudflare.com/pages/configuration/serving-pages/) · [Google canonical guidance](https://developers.google.com/search/docs/crawling-indexing/consolidate-duplicate-urls) · [Google robots specification](https://developers.google.com/crawling/docs/robots-txt/robots-txt-spec) · [Google sitemap guidance](https://developers.google.com/search/docs/crawling-indexing/sitemaps/build-sitemap)
