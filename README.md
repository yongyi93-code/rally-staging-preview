# RALLY · STAGING test build (not the real app)

This is a **non-production** build of RALLY for real-device QA. It talks only to an isolated
test backend (`rally-staging`) that holds fictional data and accepts only pre-made test
accounts. Nobody can sign up here. The real app is at rallybadminton.com.

- Every page shows a red **STAGING · build** badge.
- Push notifications are off; data here may be wiped at any time.
- Source and tests live in the private app repository; this repo only holds the built files.

The built files live in `site/`. Every push to `main` that changes `site/` is checked
(staging backend only, no production reference, no CNAME, no secrets / source maps / test
credentials) and published by `.github/workflows/deploy-staging.yml` to
https://rally-staging-preview.pages.dev/ . The workflow needs one repository secret,
`CLOUDFLARE_API_TOKEN` (Cloudflare Pages · Edit, this account only).

Build: `bd7ce5b` (see `site/version.json`).
