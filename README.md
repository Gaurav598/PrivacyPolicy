# Flux Privacy Policy

A responsive static privacy policy page for the [Flux](https://github.com/Gaurav598/Flux) demo/test ride-booking, parcel, and errand ecosystem (`FluxUser`, `FluxRider`, `admin-dashboard`, and Spring Boot backend). The site is a single self-contained `index.html` and requires no build process.

## Source review

Last reviewed against the Flux source at commit `0e7fb8f` (PR #4) on **26 December 2026**, updating the 25 December 2026 and 9 October 2026 revisions. Key updates reflected in this revision:

- Added **85/15 ride-split wallet ledgers and simulated withdrawals** (`wallets`, `wallet_transactions`, `UPI`/`BANK` payout fields, noting bank account masking vs. unmasked UPI IDs and `simulatedPayouts: true`).
- Removed outdated **CARTO basemaps** and **`ACCESS_BACKGROUND_LOCATION`** disclosures to match `ReliableMapView` / `OfflineIndiaMap` and foreground-only location manifests (`NSLocationWhenInUseUsageDescription`).
- Updated **security disclosures** for Flux's hardening changes: cleartext HTTP disabled (`usesCleartextTraffic="false"`, iOS ATS tightened, `https://` enforced in release `env.ts`, Nginx TLS 1.2/1.3 + HSTS), configured CORS allowlist, removed hardcoded admin password default, masked phone numbers in auth/OTP logs, removed `fixedOtp` generation/logging, OTP rate limits, JWT-authenticated STOMP WebSocket `CONNECT`/`SUBSCRIBE` authorization, minimal `NearbyRiderResponse` projection, and notification ownership checks—while honestly noting remaining gaps (unmasked UPI IDs in wallet history, direct S3 URLs/original filenames and logged URLs, complaint `/open` and `/{id}/resolve` endpoints not yet `ADMIN`-only, debug-only cert override in `FluxRider`, and legacy `fixedOtp` column).
- Verified from `package.json` across `FluxUser`, `FluxRider`, and `admin-dashboard` that no third-party analytics, crash-reporting, or advertising SDKs are installed.
- Modernized the static page with strict CSP (`default-src 'none'`), inline SVG favicon, OpenGraph/canonical tags, at-a-glance cards, side-by-side security comparison, visual DPDP 2025–2027 timeline, scroll-spy active TOC, copy-email button, and print/PDF control.
- Documented dev-only free subscriptions (`free-tier-enabled`), dev-optional vs. prod-required Firebase, out-of-India emulator GPS fallback, `@flux_theme_mode` local storage, in-app privacy policy links across all three apps, and the 15-second bidding-window expiry scheduler alongside the 5-minute stale-booking cleanup.
- Kept honest disclosures on missing automated account deletion, absence of fixed general retention periods, and India's **DPDP Act, 2023 / DPDP Rules, 2025** phased timeline ahead of 13 May 2027 core enforcement.

The support email address was supplied by the repository owner. Do not send privacy requests through public GitHub issues.

## Local preview

```bash
python3 -m http.server 8000 --bind 127.0.0.1
```

Open `http://127.0.0.1:8000/`.

## Publishing

This repository is laid out for GitHub Pages from `main` and `/ (root)`. The expected address after Pages is enabled is `https://gaurav598.github.io/PrivacyPolicy/`. Verify the published page before sharing that URL. See [GitHub's branch publishing instructions](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site).
