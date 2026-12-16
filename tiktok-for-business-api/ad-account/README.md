---
title: TikTok for Business Ad Account API
description: "Standard advertiser account information, terms & agreements, Pangle block lists & audience packages, and bid protection reports (excluding enterprise Business Center admin scopes)."
---

# TikTok for Business Ad Account API

Standard advertiser account information, terms & agreements, Pangle block lists & audience packages, and bid protection reports (excluding enterprise Business Center admin scopes). (9 operations, Marketing API `v1.3`, base URL `https://business-api.tiktok.com/open_api/v1.3`).

## API List

- [Get ad account details](operations/advertiser-info.json) (GET /advertiser/info/)：Get advertiser information such as account name, email and contacts. *(Permission: `Ad Account Management > Ad Account Information > Read Ad Account Information`)*
- [Get the TikTok Ad Network audience packages](operations/pangle-audience-package-get.json) (GET /pangle_audience_package/get/)：Get the TikTok Ad Network Pangle audience packages. *(Permission: `Ad Account Management > Pangle Audience Packages > Pangle Audience Packages`)*
- [Get the TikTok Ad Network block list](operations/pangle-block-list-get.json) (GET /pangle_block_list/get/)：Get the TikTok Ad Network block list. *(Permission: `Ad Account Management > Pangle Block List Management > Pangle Block List Management`)*
- [Update the TikTok Ad Network block list](operations/pangle-block-list-update.json) (POST /pangle_block_list/update/)：Update the TikTok Ad Network block list. *(Permission: `Ad Account Management > Pangle Block List Management > Pangle Block List Management`)*
- [Get bid protection history](operations/report-bid-protection-detail-get.json) (GET /report/bid_protection/detail/get/)：Get bid protection history. *(Permission: `Ad Account Management > bid protection report`)*
- [Get bid protection statuses](operations/report-bid-protection-status-get.json) (GET /report/bid_protection/status/get/)：Get bid protection statuses. *(Permission: `Ad Account Management > bid protection report`)*
- [Check the status of Terms](operations/term-check.json) (GET /term/check/)：This interface confirms the signing status of an agreement. *(Permission: `Ad Account Management > Terms and Agreements  > Terms and Agreements`)*
- [Sign Terms](operations/term-confirm.json) (POST /term/confirm/)：Use this endpoint to sign the agreement for the Lead Generation Ads feature. *(Permission: `Ad Account Management > Terms and Agreements  > Terms and Agreements`)*
- [Get Terms](operations/term-get.json) (GET /term/get/)：Get agreements (terms) that you need to sign before you can use certain features. *(Permission: `Ad Account Management > Terms and Agreements  > Terms and Agreements`)*
