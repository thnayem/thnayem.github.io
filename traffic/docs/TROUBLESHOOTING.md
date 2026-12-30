# Troubleshooting

Use this guide when the dashboard cannot connect or some repository metrics are missing.

## 404 Not Found

**Likely causes**

- The token's resource owner is not `thnayem`.
- The repository was not selected in the token's repository access list.
- The authenticated account cannot access that repository.
- The request URL has an incorrect owner/repository path.

**Checks**

1. Confirm the repository exists and owner/repository names are correct.
2. Set the token resource owner to `thnayem`.
3. Select All repositories, or explicitly include the affected repository.
4. Confirm the token has Metadata: Read-only and Administration: Read-only.
5. Disconnect, reconnect and refresh the dashboard.

GitHub can return 404 for resources the caller is not allowed to see.

## 403 Forbidden

**Likely causes**

- Missing repository permission.
- Token policy or organization approval restrictions.
- API rate limit or secondary rate limit.
- The account lacks access to the target repository.

**Checks**

1. Review token repository permissions and resource owner.
2. Check the response message and rate-limit headers in browser DevTools → Network.
3. If rate-limited, wait for the reset time rather than repeatedly refreshing.
4. If the repository belongs to an organization, check whether organization approval is required.

Do not broaden token permissions without identifying the endpoint requirement.

## 401 Bad credentials

- The token may be mistyped, expired, revoked or not yet active.
- Create or copy a valid token, reconnect, and revoke any credential that may have been exposed.
- Never share the token in a screenshot, issue, chat or support request.

## NetworkError / Failed to fetch

**Possible causes**

- Temporary connectivity or GitHub API outage.
- Browser extension, firewall, proxy or DNS filtering.
- CORS/preflight or browser policy issue.
- A request was interrupted while navigating away.

**Checks**

1. Open DevTools → Network and inspect the failed request.
2. Confirm the request host is `api.github.com` and the URL path is correct.
3. Try a clean browser session with extensions disabled.
4. Check GitHub Status: <https://www.githubstatus.com/>.
5. Retry after confirming connectivity.

A browser NetworkError is not the same as an HTTP response such as 403 or 404.

## Some repositories show zero or unavailable metrics

- GitHub may have no reportable traffic records for the selected period.
- The repository may be new or have little activity.
- One or more traffic endpoints may fail while others succeed.
- Confirm that the UI distinguishes a true numeric zero from unavailable data.

GitHub only exposes a rolling 14-day traffic window. Older daily history cannot be recovered from this endpoint.

## Weekly trend looks unusually low or negative

The weekly comparison uses only daily values returned by GitHub. If the current seven-day window contains fewer reported views than the previous seven days, the percentage can be negative. Small counts can create large percentage swings. It should not be interpreted as a long-term trend.

## LinkedIn impact is zero or unexpectedly small

The dashboard uses GitHub's popular-referrer report. It does not track LinkedIn post impressions, outbound clicks, conversions or individual campaign IDs. Some visits may appear under another hostname or may not be reported by GitHub. Treat this section as directional referral evidence.

## CSV export is empty

1. Connect successfully and wait for repository requests to finish.
2. Confirm that at least one repository has loaded traffic data.
3. Retry export after refresh.
4. If the browser blocks downloads, allow downloads for the site.

## Layout issues on mobile

- The repository table may need horizontal scrolling inside its own container.
- The overall page should not scroll horizontally.
- Check at 360px, 390px, 768px and desktop widths.
- If the whole page overflows, inspect long repository names, chart canvas sizing, toolbars and grid children with `min-width: 0`.

## Safe diagnostic information to share

When reporting a bug, share the failing endpoint path with any token removed, HTTP status, browser/version, viewport width and a redacted console error. Never share Authorization headers, personal access tokens, cookies or private repository data.
