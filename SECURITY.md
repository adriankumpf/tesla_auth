# Security policy

## Reporting a vulnerability

Please [report vulnerabilities privately](https://github.com/adriankumpf/tesla_auth/security/advisories/new) instead of opening a public issue.

Include the version (`tesla_auth --version`), your operating system and the steps to reproduce the problem. Never include real tokens, authorization codes or your password.

Only the [latest release](https://github.com/adriankumpf/tesla_auth/releases/latest) receives security fixes.

## If you shared your tokens by accident

Anyone who has your tokens can access your Tesla account through the API. Change your Tesla password first, then delete the post or file that contains the tokens and generate new ones. The old access token may keep working until it expires (the "Valid for" time shown with it).
