# GitHub Portfolio Traffic Dashboard

A static, browser-only dashboard that aggregates GitHub traffic analytics for repositories owned by [@thnayem](https://github.com/thnayem).

**Live dashboard:** https://thnayem.github.io/traffic/

## Features

- Combined repository views, unique views, clones and unique cloners
- Daily traffic chart across accessible repositories
- Week-over-week views comparison (latest 7 days vs previous 7 days)
- Repository ranking and client-side repository filter
- Popular referrers and popular content paths
- LinkedIn referral signal based on GitHub's reported referrer domains
- CSV export and per-repository links to GitHub traffic insights
- Responsive layout with horizontal scrolling confined to the repository table

## Quick start

1. Open the [dashboard](https://thnayem.github.io/traffic/).
2. Create a fine-grained personal access token following [docs/SETUP.md](./docs/SETUP.md).
3. Paste the token into the dashboard and select **Connect & load traffic**.
4. Select **Disconnect** when finished.

The token is held in page memory and sent directly from the browser to GitHub's API. It is not saved in browser storage or sent to a project backend.

## Documentation

- [Setup and token permissions](./docs/SETUP.md)
- [Architecture and data flow](./docs/ARCHITECTURE.md)
- [Troubleshooting](./docs/TROUBLESHOOTING.md)
- [Security and privacy](./SECURITY.md)
- [Changelog](./CHANGELOG.md)

## Data limitations

GitHub's traffic API exposes a rolling **14-day** window. The dashboard does not retain historical snapshots, so its weekly comparison is calculated from the daily data currently returned by GitHub. It is not a lifetime analytics product.

GitHub reports traffic as estimates. Unique views and unique cloners are summed per repository; the same person can be counted in more than one repository. Referrer domains are signals, not proof that a specific social post caused a visit. GitHub does not provide LinkedIn impressions, clicks, conversions, or post-level attribution through these endpoints.

## Technology

HTML, CSS and vanilla JavaScript using the GitHub REST API, hosted on GitHub Pages. No build step, server, database, or third-party JavaScript dependency is required.

## Development and testing

For changes to `traffic/index.html`:

1. Review the diff for accidental token values, private data, and unrelated changes.
2. Check JavaScript syntax and inspect browser console/network errors.
3. Test connect, refresh, CSV export and disconnect with a least-privilege test token.
4. Test responsive layouts at narrow mobile, tablet and desktop widths.
5. Confirm the GitHub Pages URL loads after deployment.

See [Troubleshooting](./docs/TROUBLESHOOTING.md) for known API and browser failure modes.

## License

The repository-level licensing terms in the parent repository apply. Do not assume third-party marks, GitHub logos, or GitHub service content are relicensable.
