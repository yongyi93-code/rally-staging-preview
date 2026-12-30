# RALLY · STAGING test build (not the real app)

This is a **non-production** build of RALLY for real-device QA. It talks only to an isolated
test backend (`rally-staging`) that holds fictional data and accepts only pre-made test
accounts. Nobody can sign up here. The real app is at rallybadminton.com.

- Every page shows a red **STAGING · build** badge.
- Push notifications are off; data here may be wiped at any time.
- Source and tests live in the private app repository; this repo only holds the built files.

Build: `00ee240` (see `version.json`).
