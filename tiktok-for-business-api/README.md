---
title: TikTok API for Business Models
description: "AI-friendly entry point for TikTok API for Business (Marketing API v1.3) models covering Ziniao Nexus approved permissions including OAuth, Ad Accounts, Ads Management (GMV Max & Upgraded Smart+), Reporting (GMV Max & Integrated), Audiences, Creative Assets, Pixels, DPA Catalogs, Creators, Comments, Automated Rules, Diagnosis, Measurement, Custom Conversions, and Tools."
---

# TikTok API for Business Models (v1.3)

This catalog contains **352 operation-level Swagger 2.0 JSON files** across **15 modules** for **TikTok API for Business (Marketing API `v1.3`)**, synced from `https://business-api.tiktok.com/portal/docs` as of 2026-12-16 and aligned with the 13 approved permissions of **Ziniao Nexus** (plus OAuth and no-permission `/tool/*` metadata endpoints).

- **Base URL**: `https://business-api.tiktok.com/open_api/v1.3`
- **Authentication Header**: `Access-Token: <long_term_access_token>` (obtained via [Obtain Long-Term Access Token](authorization/operations/oauth2-access-token.json); see [offline-docs/authentication-guide.md](offline-docs/authentication-guide.md))
- **Offline Reference Values**: For return codes, enum values, basic/SAN/SKAN report metrics, **GMV Max report metrics**, location codes, and currency budget rules, see [offline-docs/README.md](offline-docs/README.md).
- **Important Platform Migration Notice (2027-01-01)**: Per TikTok API for Business official announcements, legacy manual campaign creation endpoints (`/campaign/create/`, `/adgroup/create/`, etc.) are phasing out support for non-Search Legacy Manual Flow under Sales, App Promotion, and Lead Generation objectives. Prefer **GMV Max** (`/campaign/gmv_max/*`, `/gmv_max/report/get/`) and **Upgraded Smart+** (`/smart_plus/*`) endpoints for new integrations.

## Modules

- [TikTok for Business Authorization API](authorization/README.md) (5 operations)：OAuth 2.0 long-term access token exchange, token revocation, authorized advertiser listing, and user profile lookup.
- [TikTok for Business Ad Account API](ad-account/README.md) (9 operations)：Standard advertiser account information, terms & agreements, Pangle block lists & audience packages, and bid protection reports (excluding enterprise Business Center admin scopes).
- [TikTok for Business Ads Management API](ads-management/README.md) (99 operations)：Campaigns, Ad Groups, Ads, GMV Max Campaigns (Product & LIVE), Upgraded Smart+ Campaigns, Search Ads negative keywords, Split Tests, Change Logs, and Campaign Labels.
- [TikTok for Business Reporting API](reporting/README.md) (16 operations)：Synchronous & asynchronous integrated reports, GMV Max Campaign reports, Upgraded Smart+ reports, Ad Insight, Creative Fatigue Insight, and MMM data reports.
- [TikTok for Business Audience Management API](audience/README.md) (21 operations)：Custom audiences creation, updates, reading, lookalikes, and sharing.
- [TikTok for Business Creative Management API](creative/README.md) (73 operations)：Ad videos, images, chunked uploads, TikTok posts & Spark Ads identities, creative tools, discovery, dynamic scenes, recommendations, Smart Fix, playable ads, instant pages, and music.
- [TikTok for Business Pixel Management API](pixel/README.md) (8 operations)：TikTok Pixel creation, updates, reading, events configuration, and pixel-level reporting.
- [TikTok for Business DPA Catalog Management API](dpa-catalog/README.md) (48 operations)：Dynamic Product Ads catalogs, products, feeds, product sets, catalog videos, templates, event source bindings, insights, and diagnostics.
- [TikTok for Business TikTok Creator API](creator/README.md) (8 operations)：Creator insights, creator media, and creator TTO campaign management.
- [TikTok for Business Ad Comments API](comments/README.md) (16 operations)：Ad comment reading, moderation/replying, and blocked word management.
- [TikTok for Business Automated Rules API](automated-rules/README.md) (8 operations)：Automated campaign/ad-group/ad optimization rules creation, updates, and status queries.
- [TikTok for Business Ad Diagnosis API](diagnosis/README.md) (1 operations)：Ad diagnosis suggestions retrieval and adoption.
- [TikTok for Business Measurement API](measurement/README.md) (5 operations)：Web pixel, app, and conversion event reporting.
- [TikTok for Business Custom Conversion Management API](custom-conversion/README.md) (5 operations)：Custom conversion rules creation, updates, and retrieval.
- [TikTok for Business Tools & Targeting Metadata API](tools/README.md) (30 operations)：No-permission metadata lookup endpoints for regions, languages, OS/device/carrier, targeting lists, contextual tags, bid recommendations, attribution windows, and keyword ideas.
