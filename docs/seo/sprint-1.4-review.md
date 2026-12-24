# Sprint 1.4 — Google Search Console Review

24 December 2026 · justinho.sg · Awaiting owner approval

[Previous review — Sprint 1.3 production acceptance](sprint-1.3-review.md)

## Summary

**Sprint 1.4 implementation activities are complete.** On 24 December 2026, the owner confirmed successful resubmission of the [canonical sitemap index](https://justinho.sg/sitemap-index.xml), a passing homepage live inspection and nine successful manual indexing requests. Google’s processing and indexing outcomes remain pending.

## Search Console baseline

Search Console data was last updated on **21 December 2026**, before the owner’s submissions. The report showed **3 indexed URLs and 15 non-indexed URLs**. The four categories below account for all 15 non-indexed URLs.

| Reason | URLs |
|---|---:|
| Duplicate without user-selected canonical | 7 |
| Page with redirect | 4 |
| Not found (404) | 1 |
| Crawled — currently not indexed | 3 |

## Homepage live inspection

The owner reported the following results for the homepage on 24 December 2026.

| Check | Result |
|---|---|
| Live inspection | Passed |
| Crawl allowed | Yes |
| Page fetch | Successful |
| Indexing allowed | Yes |
| User-declared canonical | [https://justinho.sg/](https://justinho.sg/) |
| Google-selected canonical | Pending |

## Manual indexing requests

The owner successfully submitted all nine requests on 24 December 2026. Indexing decisions remain pending for this review.

1. [Homepage](https://justinho.sg/)
2. [Portfolio](https://justinho.sg/portfolio/)
3. [About](https://justinho.sg/about/)
4. [Contact](https://justinho.sg/contact/)
5. [Journal](https://justinho.sg/journal/)
6. [Building Within Constraints](https://justinho.sg/journal/building-within-constraints/)
7. [The Moments Between](https://justinho.sg/journal/the-moments-between/)
8. [FairPrice — Meet the Fairmily](https://justinho.sg/portfolio/fairprice-meet-the-fairmily/)
9. [Opening New Production Facility](https://justinho.sg/portfolio/opening-new-production-facility/)

## Monitoring schedule

| Date | Review |
|---|---|
| 31 December 2026 | Check initial indexing outcomes for the nine submitted URLs and compare coverage with the 21 December baseline. |
| 7 January 2027 | Check the sitemap’s last read, processing status and discovered URL count. Compare Google-selected canonicals with user-declared canonicals where available. |
| 24 January 2027 | Conduct the one-month SEO health review. Compare indexed and non-indexed counts by reason and investigate persistent exclusions. |

## Outstanding items

- Google’s canonical selection, updated sitemap processing and actual indexing outcomes await follow-up.
- The cause of the three “Crawled — currently not indexed” exclusions remains unconfirmed.
- Minor technical debt from Sprint 1.3 remains deferred, including alternate-origin robots.txt responses, public pages.dev access and two-hop redirects for URLs requiring both hostname and path correction.
