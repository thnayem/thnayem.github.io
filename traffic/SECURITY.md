# Security and privacy

## Credential handling

- The dashboard accepts a user-provided GitHub fine-grained personal access token.
- The token is kept in JavaScript memory for the active page session.
- Requests are sent directly from the browser to `api.github.com`.
- The application does not intentionally send the token to a project backend, persist it in localStorage/sessionStorage, or include it in CSV exports.
- Disconnect clears the page's in-memory token reference. It does not revoke the token at GitHub.

## User responsibilities

- Create a dedicated, least-privilege token with a practical expiration.
- Restrict repository access to the repositories that need reporting.
- Do not share the token or expose it in screenshots, screen recordings, browser logs, issues, pull requests or commits.
- Revoke the token immediately if it may have been exposed.
- Do not use this dashboard on a shared or untrusted device while authenticated.

## Reporting a vulnerability

Do not publish credentials, exploit details or sensitive repository information in a public issue. Contact the repository owner privately through GitHub's available private contact channels and include a concise description, affected file/endpoint and safe reproduction steps.

## Scope

This document describes the intended behavior of the current static dashboard. It is not a guarantee that the browser, extensions, operating system or GitHub account are free from compromise. Review source changes before deploying them.
