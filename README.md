# rebelstack.app associated domains

This repository intentionally publishes only the Apple App Site Association
metadata required by RebelStack applications. It does not host a website.

The association contract provides:

- Universal Links for RebelStack on the primary site paths.
- Universal Links for cmux under `/cmux`.
- Shared web credentials and passkeys for the current RebelStack app while
  retaining its legacy signing identities.

API and `.well-known` paths remain web/server-owned and do not open an app.

The public endpoint is:

`https://rebelstack.app/.well-known/apple-app-site-association`
