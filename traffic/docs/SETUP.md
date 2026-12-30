# Setup and GitHub token permissions

The dashboard is a static page. It calls GitHub directly from the browser; there is no server-side token exchange.

## 1. Create a fine-grained personal access token

Open <https://github.com/settings/personal-access-tokens/new> and create a token with:

- **Token name:** for example, `Portfolio Traffic Dashboard`
- **Resource owner:** `thnayem`
- **Repository access:** All repositories (or explicitly select every repository you want to inspect)
- **Repository permissions:**
  - **Metadata:** Read-only
  - **Administration:** Read-only

Do not grant Contents, Actions, Issues, Pull requests, or write permissions for this dashboard's current read-only use case. If GitHub changes its permission requirements, follow the endpoint documentation and grant only the minimum additional permission necessary.

Set a practical expiration and keep the token private.

## 2. Connect

1. Open <https://thnayem.github.io/traffic/>.
2. Paste the token into the password field.
3. Select **Connect & load traffic**.
4. Confirm that repositories show an accessible status and metrics load.

The token is used as a bearer token in requests to `https://api.github.com`.

## 3. Disconnect and revoke

- Select **Disconnect** in the dashboard to clear the in-memory token from the current page.
- To invalidate the credential itself, open <https://github.com/settings/personal-access-tokens>, find the token, and revoke it.
- Disconnecting does not revoke the token at GitHub.

## 4. Permission and access notes

- The authenticated GitHub account must be able to access the repositories being queried.
- The token's resource owner and repository selection must include the target repositories.
- Private repositories require the token to be authorized for those repositories.
- GitHub may return `404` for inaccessible resources; do not assume every 404 means the repository does not exist.
- Use a token belonging to the repository owner or an account with the required repository access.

## 5. Local development

No package manager or build step is required. Serve the repository root with any static HTTP server and open `/traffic/`, or open the page directly for basic markup inspection. Browser fetch/CORS behavior is best tested from an HTTP(S) origin.

Never add a real token to source files, query strings, screenshots, browser console logs, test fixtures, or commits.
