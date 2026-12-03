# v0.3.3 (2026-12-02)

- The release zip holds a single `saml_auth/` folder (with `vendor/`), so `cv dl saml_auth@<zip url>` and "install from URL" can install it. Earlier zips had the files at the top level.
- A release fails if its tag and info.xml's version disagree.
- Composer installs leave out the CI files (`export-ignore`).
