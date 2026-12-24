# Sprint 1.2 — Core indexing infrastructure

24 December 2026 · main · baseline 8dfaacb · local review pending approval

[Previous audit](sprint-1.1-audit.md)

## Executive summary

The production build retains all 20 public pages and adds a top-level error document. Each public page now declares its sitemap URL. All 133 internal page links on those pages point to final paths. No existing page content, titles, styles or media changed. Cloudflare behaviour remains to be verified after an approved deployment.

## Completed tickets and decisions

| Ticket | Implementation |
|---|---|
| SEO-101 | MainLayout resolves the slash-normalised Astro.url.pathname against the configured Astro.site. This selects the HTTPS apex independently of the request host and excludes queries and fragments. |
| SEO-102 | The error page reuses MainLayout, global styles and navigation with a short message and home link. The is404 flag emits noindex instead of a canonical. The existing sitemap integration already excludes the error document. |
| SEO-103 | A static robots file allows public crawling and declares https://justinho.sg/sitemap-index.xml. Cloudflare retains ownership of its managed crawler rules. |
| SEO-104 | Ten explicit Pages 301 rules cover both forms of /home to /, /edits, /shoots and /directing to /portfolio/, and /stills to /photography/. No catch-all or contact override. |
| SEO-105 | Normalised page anchors and data-driven card URLs at their sources. No global URL rewrite. |
| SEO-106 | Built before and after editing, compared rendered HTML, parsed XML, checked static rules and exercised Astro preview. |

## File inventory

Created public/robots.txt, public/_redirects, src/pages/404.astro, docs/seo/sprint-1.1-audit.md and docs/seo/sprint-1.2-review.md. The repository had no existing audit document or docs directory. The previous audit is archived from the conversation in consolidated form.

Modified these 20 files under src, grouped by directory.

| Directory | Files |
|---|---|
| layouts | MainLayout.astro |
| components | ProjectCard.astro |
| data | journal.js, portfolio.js |
| pages | index.astro, photography.astro |
| pages/journal | building-within-constraints.astro, it-all-starts-with-writing.astro, the-moments-between.astro |
| pages/photography | behind-the-scenes.astro, jeju-haenyeo.astro, touch-rugby.astro |
| pages/portfolio | baybeats-b-sides.astro, fairprice-meet-the-fairmily.astro, income-comeback-workouts.astro, income-orange-force.astro, nexgen-surprise.astro, opening-new-production-facility.astro, special-olympics-winter-games.astro, sushiro-all-star.astro |

## Local validation

Node 26.13.1 and existing Astro 6.4.6 dependencies. Both npm run build executions succeeded.

| Check | Result |
|---|---|
| Output inventory | Original 20 index.html files plus dist/404.html only |
| Canonicals and indexing | 20/20 had exactly one matching canonical and no noindex |
| XML | Parsed both sitemap documents with the sitemap namespace. One index reference to sitemap-0.xml and exactly 20 unique intended URLs, no legacy or error paths |
| Regression comparison | All 20 generated HTML files matched the baseline byte for byte after accounting for the canonical element and approved page href changes. This includes inline CSS, titles, descriptions, text and media references. |
| Links | 133 page anchor occurrences resolved to intended direct paths. Linked internal files existed. |
| Error document | Home link, noindex and no canonical. Astro preview returned HTTP 404 for /missing-sprint12 and /nested/missing-sprint12. |
| Robots | Exact generated wildcard allow and absolute sitemap declaration checked |
| Redirects | Built _redirects matched all ten expected source, destination and status triples. Every target is a public page outside the source set. No loops or chains within the rules. |
| Preview | /about/?ref=test, /contact and /contact/ returned 200. Production previously returned 308 for /contact. |
| Source hygiene | git diff --check passed. No dependency, Astro config or global stylesheet changes. |

## Limitations and Sprint 1.3 production checks

Astro preview does not execute Cloudflare Pages rules. Redirect checks were static. Visual preservation was checked through rendered HTML and CSS comparison without browser screenshots. No deployment, dashboard, email protection or Search Console changes occurred.

1. After release approval, verify the deployed revision. GET both forms of all five legacy paths and check one 301 to the approved target followed by 200. Confirm /contact still returns 308 to /contact/.
2. Request arbitrary missing and nested paths and /sitemap.xml. Check for HTTP 404 and no homepage fallback. Check the error document for noindex and no canonical.
3. Verify robots.txt is text/plain, retains managed crawler policy, includes the sitemap declaration and has no HTML. Fetch both XML documents and recheck all 20 live URLs, headers, canonical tags and internal links.
4. Review existing Cloudflare rules before separately approving www consolidation. Test both protocols and hosts with nested paths and query strings. Preserve path and query, avoid loops and confirm HTTPS apex destinations.
5. Record live evidence before Search Console follow-up. Indexing outcomes remain outside local verification.

## Rollback

Before commit, inspect git status and git diff and preserve any subsequent work. Restore only this sprint’s source edits from 8dfaacb and remove only the three newly created runtime files listed above. Retain both documents for history. Rebuild and compare with the 20-page baseline. If already released, restore the last known good Pages deployment with owner approval and revert the sprint changes in source control before the next release. Confirm the active revision and repeat HTTP checks. Rollback may restore the former homepage fallback and duplicate URL behaviour.
