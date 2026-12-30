# Architecture and data flow

## Overview

The dashboard is a static single-page application implemented in `traffic/index.html`. HTML provides the interface, CSS provides the responsive layout, and vanilla JavaScript handles authentication, API requests, aggregation, rendering and CSV export.

There is no application server, database, build pipeline, or external JavaScript framework.

## Request flow

1. The user enters a fine-grained GitHub personal access token.
2. JavaScript keeps the token in a page-level variable.
3. The browser calls the GitHub REST API directly with an Authorization bearer header and API version header.
4. The dashboard discovers repositories accessible to the account.
5. For each repository, it requests traffic views, clones, popular referrers and popular paths.
6. The page aggregates daily totals and repository summaries, then renders the chart, weekly comparison, ranking, referral summary and popular content.
7. CSV export serializes loaded repository metrics; it does not include the token.

## GitHub REST API resources

- `GET /user/repos` — repositories visible to the authenticated user
- `GET /repos/{owner}/{repo}/traffic/views` — daily views and uniques
- `GET /repos/{owner}/{repo}/traffic/clones` — daily clones and unique cloners
- `GET /repos/{owner}/{repo}/traffic/popular/referrers` — popular referrers
- `GET /repos/{owner}/{repo}/traffic/popular/paths` — popular repository paths

GitHub's traffic API provides a rolling 14-day window. Availability and returned records depend on repository access and GitHub reporting.

## Aggregation rules

- Total views and clones are sums of per-repository daily counts returned by GitHub.
- Unique views and unique cloners are summed per repository. These are not globally deduplicated people.
- Daily chart values are grouped by UTC date across repositories.
- Weekly trend compares the newest seven daily view values with the preceding seven values in the available window.
- Repository ranking is based on the traffic metrics shown in the table.
- LinkedIn impact groups reported referrer hostnames associated with LinkedIn (for example, `linkedin.com`, `com.linkedin.android` and `lnkd.in`). It is a referral signal only, not post-level campaign attribution.

## Error handling

Requests are evaluated per repository so an inaccessible endpoint can be reported without discarding successful results from other repositories. The UI should distinguish unavailable/error data from a genuine zero. Browser network failures, API permission errors, rate limits and missing traffic data are not equivalent.

## Responsive behavior

The page uses CSS grid breakpoints for summary cards and lower analytics panels. The repository table is placed in an overflow container so a wide table can scroll horizontally without forcing the entire page to overflow on narrow screens. Verify actual mobile rendering after layout changes.
