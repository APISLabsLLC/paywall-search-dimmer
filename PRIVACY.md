# Privacy Policy — Paywall Search Dimmer

**Publisher:** Apis Labs LLC  
**Effective Date:** December 8, 2026

## Overview
Paywall Search Dimmer runs entirely inside your web browser without collecting, logging, or transmitting personal data. Apis Labs LLC does not operate any backend servers for this extension and never receives your search queries, browsing history, or blocked site list.

## Information Stored Locally
The extension uses your browser's built-in `storage.sync` API solely to save your personal settings:
- **Blocked Domains List:** Website hostnames you choose to dim or hide in search results.
- **Display Preference:** Whether paywalled results are dimmed or completely hidden.

This data stays strictly within your browser profile (and your personal browser sync account, if enabled) and is never accessible to Apis Labs LLC or any third party.

## Data Collection & Third-Party Sharing
- **No Tracking:** We do not collect search queries, visited URLs, IP addresses, or device identifiers.
- **No Analytics or Ads:** The extension contains zero third-party scripts, trackers, or advertisements.
- **No Data Sharing:** No user data is ever sold, rented, or shared.

## Permissions Justification
- **`storage`:** Used only to remember your blocklist and dim/hide toggle state between sessions.
- **Host Access (`google.com`, `bing.com`, `duckduckgo.com`):** Used exclusively on search results pages to detect domains in your blocklist, apply visual dimming or hiding, and render inline Block/Unblock buttons.

## Contact
For questions regarding this policy, please open an issue in this repository or reach out via [apislabs.net](https://apislabs.net).
