# Flux Privacy Policy

A responsive static privacy policy page for the [Flux](https://github.com/Gaurav598/Flux) demo/test ride-booking, parcel, and errand ecosystem (`FluxUser`, `FluxRider`, `admin-dashboard`, and Spring Boot backend). The site is a single self-contained `index.html` and requires no build process.

## Source review

Last reviewed against the Flux source on **25 December 2026** (updating the initial 9 October 2026 policy). Key updates reflected in this revision:

- Expanded scope to cover the React `admin-dashboard` in addition to both mobile apps and the backend.
- Added external services actually used in the mobile apps: **LocationIQ** (autocomplete, reverse geocoding, nearby places, and driving routes) and **CARTO Basemaps** tile hosting, alongside Google Firebase, Google Maps, and Amazon S3.
- Documented rider model document fields (driving licence, Aadhaar, PAN, RC, insurance, PUC, vehicle photo, selfie with vehicle), parcel/errand fields, camera and photo library usage, Android `ACCESS_BACKGROUND_LOCATION` declaration, and local `AsyncStorage`/`localStorage` usage.
- Clarified payment dependencies (Stripe disabled; Razorpay dependency present in Gradle but unused in payment service) and current demo security limitations (cleartext HTTP test configs, permissive CORS, and sensitive values logged by backend code).
- Documented the 5-minute `BookingCleanupScheduler` (1-hour stale `PENDING`/`BIDDING` booking cleanup) while keeping the honest disclosure that there is no fixed general retention period, automated account deletion, or standardized manual removal process across PostgreSQL, Firebase, S3, and logs.
- Added a factual status note on India's **DPDP Act, 2023** and **DPDP Rules, 2025** phased timeline ahead of full core enforcement on 13 May 2027 (without claiming full demo compliance).

The support email address was supplied by the repository owner. Do not send privacy requests through public GitHub issues.

## Local preview

```bash
python3 -m http.server 8000 --bind 127.0.0.1
```

Open `http://127.0.0.1:8000/`.

## Publishing

This repository is laid out for GitHub Pages from `main` and `/ (root)`. The expected address after Pages is enabled is `https://gaurav598.github.io/PrivacyPolicy/`. Verify the published page before sharing that URL. See [GitHub's branch publishing instructions](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site).
