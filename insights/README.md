# Website Insights Dashboard

Private SEO and visitor analytics for [https://thnayem.github.io/](https://thnayem.github.io/).

Open: https://thnayem.github.io/insights/

## What it reports

- GA4: active users, sessions, page views, organic search sessions, daily user trend, top page paths, countries and traffic channels.
- Google Search Console: clicks, impressions, CTR, average position, daily clicks and top search queries.
- Date ranges: 7, 28 and 90 days.
- Read-only Google OAuth scopes. No client secret is used in the browser. Access tokens remain in page memory and are not written to local storage.
- OAuth Client ID, GA4 Property ID and Search Console property URL are stored locally in this browser only.

## First-time setup

### 1. Create GA4

1. Go to https://analytics.google.com/ and create a GA4 property for `thnayem.github.io`.
2. Create a Web data stream with URL `https://thnayem.github.io`.
3. Copy the Measurement ID (format: `G-XXXXXXXXXX`).
4. Install the Google tag in the `<head>` of the website. Do not publish a placeholder Measurement ID. Once the real ID is available, add the tag to the root `index.html` and verify it with Tag Assistant / Realtime.
5. Copy the numeric GA4 Property ID (not the Measurement ID) from Admin > Property details.

GA4 documentation: https://developers.google.com/analytics/devguides/collection/ga4

### 2. Set up Search Console

1. Go to https://search.google.com/search-console/
2. Add URL-prefix property: `https://thnayem.github.io/`.
3. Select HTML file verification. Download the exact verification file Google gives you and place it in the repository root, preserving its exact filename and contents.
4. Commit and deploy, then click Verify in Search Console.
5. Submit sitemap: `https://thnayem.github.io/sitemap.xml`.

Do not delete existing Google verification files unless you have confirmed they are obsolete. Search Console property URL must match the verified property exactly.

### 3. Enable APIs and configure OAuth

1. Create/select a project at https://console.cloud.google.com/.
2. Enable Google Analytics Data API: https://console.cloud.google.com/apis/library/analyticsdata.googleapis.com
3. Enable Search Console API: https://console.cloud.google.com/apis/library/searchconsole.googleapis.com
4. Configure Google Auth Platform / OAuth consent screen. Add the Google account that will use the dashboard as a test user while the app is in Testing.
5. Create OAuth Client ID > Web application.
6. Add this exact Authorized JavaScript origin: `https://thnayem.github.io` (no trailing slash or path).
7. Copy the OAuth Client ID. Do not put a client secret in this static website.
8. Grant the Google account access to the GA4 property and verified Search Console property.

API setup references:
- https://developers.google.com/webmaster-tools/v1/prereqs
- https://developers.google.com/webmaster-tools/v1/how-tos/authorizing
- https://developers.google.com/analytics/devguides/reporting/data/v1/quickstart

### 4. Connect dashboard

Open https://thnayem.github.io/insights/, enter:
- OAuth Web Client ID
- Numeric GA4 Property ID
- Search Console property URL: `https://thnayem.github.io/`

Save settings, then choose Sign in with Google and authorize read-only access.

## Important notes

- This is a static, browser-side dashboard. It does not contain a server, service-account key, client secret, or fabricated sample metrics.
- GA4 cannot report visits from before its tag was installed.
- Search Console performance data starts when Google has indexed and recorded the property; it is not retroactive. Search Console reporting has a processing delay and recent dates may be incomplete.
- Search Console average position is an aggregate metric, not a guaranteed fixed rank for one keyword.
- The current dashboard uses OAuth access tokens in memory. Closing/reloading the tab clears the token; reconnect when needed.
- Do not commit OAuth client secrets, access tokens, service-account JSON keys, or private analytics exports.
- This dashboard is marked `noindex,nofollow`; it is not an authentication boundary. Treat the URL as discoverable and rely on Google OAuth for data access.
