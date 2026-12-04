# PriceProof — Public Case Study

**Focus:** Applied AI verification and retail price intelligence  
**Source code:** Private  
**Status:** Deployed demonstration; not presented as verified production

## Overview

PriceProof compares products across Greek retailers and evaluates whether advertised discounts are supported by trusted price history. It combines structured extraction with an LLM verification gate and deterministic price safeguards.

## My work

- Built retailer search, variant selection, tracking and scheduled refresh workflows.
- Added product-price verification that rejects accessories, instalments, incompatible generations and ambiguous evidence.
- Implemented persistent background jobs, caching, price history and daily-median deal classifications.
- Added Greek/English UX, CSV export and structured logs.

## Verified at audit time

- **17 regression tests passed**
- **86 price-history points across 12 retailer offers**
- **75 AI-verified history points**
- Standalone production-server check returned HTTP 200

These are point-in-time demonstration metrics, not model-accuracy or adoption figures.

## Production boundary

Authentication, per-user ownership and additional operational hardening are required before public production use. No public production URL is claimed.

## Confidentiality

Application source, historical local Git data, credentials, external-service configuration, prompt material and reusable extraction logic remain private.
