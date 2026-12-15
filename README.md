# Marketing Measurement Reliability Lab

# Overview

This project investigates how accurately marketing analytics platforms capture user interactions, conversions and acquisition sources under different browsing conditions and AI-driven customer journeys.

# Tools

Google Analytics 4, Google Tag Manager, Chrome DevTools, Google Sheets, Google Colab and Python.

## Experiments

| ID | Experiment |
|---|---|
| E01 | Controlled measurement baseline |
| E02 | Browser privacy and content blocking |
| E03 | Consent settings |
| E04 | AI assistant referral tracking |
| E05 | AI web vs. mobile app referrals |
| E06 | AI discovery without a direct click |
| E07 | AI-assisted multichannel journeys |
| E08 | AI agent vs. human interactions |

## E01 — Controlled Measurement Baseline

### Objective

Establish a baseline for GA4 measurement accuracy under controlled browsing conditions.

### Setup

- Website: [Web Analytics Sandbox](https://sneharkumar.github.io/sandbox/)
- Browser: Chrome Incognito
- Device: Desktop (macOS)
- Ad blocker, device emulation and debug mode disabled
- 10 planned runs with fresh sessions and run-specific UTM parameters

### Events Tested

| User Action | Expected Event | Ground Truth |
|---|---|---|
| Load website | `page_view` | Website loaded |
| Download resume | `resume_download` | PDF downloaded |
| Submit contact form | `form_submit` | Lead stored in Google Sheets |

### Methodology

- Generate controlled website visits using UTM-tagged URLs.
- Perform and independently verify each user action.
- Inspect event transmission using Chrome DevTools.
- Compare verified actions against recorded GA4 events and acquisition data.

### Initial Observations

The diagnostic pilot confirmed that the expected events could be triggered. However, inconsistent device and session conditions excluded it from baseline analysis.

The first formal run confirmed session consistency, UTM parameter retention, successful PDF downloads and lead storage in Google Sheets.

Two resume downloads occurred instead of one. This deviation is documented in the notebook.

Exact event counts, processed GA4 data and acquisition accuracy remain pending validation.
