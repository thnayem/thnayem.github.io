# GitHub Portfolio Traffic Dashboard

A static, browser-only dashboard for aggregating GitHub traffic across all repositories owned by **thnayem**.

## Open the dashboard

After the GitHub Pages deployment completes:

**https://thnayem.github.io/traffic/**

## What it shows

- Total repository views, unique views, clones and unique cloners
- Daily views and clones aggregated across repositories
- Per-repository traffic comparison with direct links to GitHub Insights
- Popular referrers and popular content paths
- Repository filter and CSV export

## Connect a token

Create a **fine-grained personal access token** at <https://github.com/settings/personal-access-tokens/new>.

Use these settings:

- Resource owner: \`thnayem\`
- Repository access: All repositories
- Repository permissions:
  - Metadata: Read-only
  - Administration: Read-only

No write permissions are required. The traffic endpoints require repository write access for the authenticated user, and the fine-grained token must include Administration read access.

## Privacy

The token is entered into the page at runtime and held only in JavaScript memory. It is sent directly from the browser to \`api.github.com\` as an Authorization header. The dashboard does not send the token to a third-party server, store it in localStorage/sessionStorage, or include it in CSV exports. Disconnect clears the in-memory token.

Only use a token you created yourself. Do not paste it into chats, issues, source code, or commit it to Git.

## Data limitations

GitHub's traffic API exposes the most recent **14 days** only. The dashboard does not create historical backups. Unique visitors are summed per repository, so a person visiting multiple repositories can be counted more than once. Traffic data is an estimate.

## Technical

This is a static HTML/CSS/JavaScript page. No build process, external JavaScript library, backend, database, or GitHub Actions secret is required.
