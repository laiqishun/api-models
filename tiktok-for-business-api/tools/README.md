---
title: TikTok for Business Tools & Targeting Metadata API
description: "No-permission metadata lookup endpoints for regions, languages, OS/device/carrier, targeting lists, contextual tags, bid recommendations, attribution windows, and keyword ideas."
---

# TikTok for Business Tools & Targeting Metadata API

No-permission metadata lookup endpoints for regions, languages, OS/device/carrier, targeting lists, contextual tags, bid recommendations, attribution windows, and keyword ideas. (30 operations, Marketing API `v1.3`, base URL `https://business-api.tiktok.com/open_api/v1.3`).

## API List

- [Get action categories](operations/tool-action-category.json) (GET /tool/action_category/)：Get action categories. *(Permission: `No permission needed.`)*
- [Get available attribution sources and data sources for an app](operations/tool-available-attribution-source.json) (GET /tool/available/attribution_source/)：Get available attribution sources and data sources for an app. *(Permission: `No permission needed.`)*
- [Get a suggested bid](operations/tool-bid-recommend.json) (POST /tool/bid/recommend/)：Get a suggested bid value for your ad group based on basic campaign and ad group settings like objectives, conversion events, and locations. *(Permission: `No permission needed.`)*
- [Get the authorization status of a Brand Safety partner](operations/tool-brand-safety-partner-authorize-status.json) (GET /tool/brand_safety/partner/authorize/status/)：Get Brand Safety partner authorization status. *(Permission: `No permission needed.`)*
- [Get carriers](operations/tool-carrier.json) (GET /tool/carrier/)：Get carriers. *(Permission: `No permission needed.`)*
- [Get available content exclusion categories](operations/tool-content-exclusion-get.json) (GET /tool/content_exclusion/get/)：Get available content exclusion categories. *(Permission: `No permission needed.`)*
- [Get details of content exclusion categories](operations/tool-content-exclusion-info.json) (GET /tool/content_exclusion/info/)：Get info of content exclusion categories. *(Permission: `No permission needed.`)*
- [Get available contextual tags](operations/tool-contextual-tag-get.json) (GET /tool/contextual_tag/get/)：Get available contextual tags. *(Permission: `No permission needed.`)*
- [Get details of contextual tags](operations/tool-contextual-tag-info.json) (GET /tool/contextual_tag/info/)：Get info of contextual tags. *(Permission: `No permission needed.`)*
- [Get device models](operations/tool-device-model.json) (GET /tool/device_model/)：Get device models. *(Permission: `No permission needed.`)*
- [Get Search Ads Campaign Health diagnoses](operations/tool-diagnosis-search-health.json) (GET /tool/diagnosis/search/health/)：Get Search Ads Campaign Health diagnoses. *(Permission: `No permission needed.`)*
- [Get targeting hashtags by ID](operations/tool-hashtag-get.json) (GET /tool/hashtag/get/)：Get targeting hashtags by ID. *(Permission: `No permission needed.`)*
- [Search for targeting hashtags](operations/tool-hashtag-recommend.json) (GET /tool/hashtag/recommend/)：Search for targeting hashtags. *(Permission: `No permission needed.`)*
- [Get general interest categories](operations/tool-interest-category.json) (GET /tool/interest_category/)：Get general interest categories. *(Permission: `No permission needed.`)*
- [Get additional interest categories by ID](operations/tool-interest-keyword-get.json) (GET /tool/interest_keyword/get/)：Get additional interest categories by ID. *(Permission: `No permission needed.`)*
- [Search for additional interest categories](operations/tool-interest-keyword-recommend.json) (GET /tool/interest_keyword/recommend/)：Search for additional interest categories. *(Permission: `No permission needed.`)*
- [Get languages](operations/tool-language.json) (GET /tool/language/)：Get languages. *(Permission: `No permission needed.`)*
- [Get a TikTok in-app link](operations/tool-open-url.json) (GET /tool/open_url/)：Get TikTok in-app links. *(Permission: `No permission needed.`)*
- [Get OS versions](operations/tool-os-version.json) (GET /tool/os_version/)：Get OS versions. *(Permission: `No permission needed.`)*
- [Get region calling codes and region codes for phone numbers](operations/tool-phone-region-code.json) (GET /tool/phone_region_code/)：Get region calling codes and region codes for phone numbers. *(Permission: `No permission needed.`)*
- [Get available locations by different settings](operations/tool-region.json) (GET /tool/region/)：Get available locations based on different settings. *(Permission: `No permission needed.`)*
- [Discover new keywords](operations/tool-search-keyword-keyword-idea.json) (GET /tool/search_keyword/keyword_idea/)：Discover new keywords. *(Permission: `No permission needed.`)*
- [Get recommended search keywords](operations/tool-search-keyword-recommend.json) (GET /tool/search_keyword/recommend/)：Get recommended search keywords. *(Permission: `No permission needed.`)*
- [Obtain details about location targeting tags by ID](operations/tool-targeting-info.json) (POST /tool/targeting/info/)：Obtain details about location targeting tags by ID. *(Permission: `No permission needed.`)*
- [Get internet service providers](operations/tool-targeting-list.json) (GET /tool/targeting/list/)：Get internet service providers. *(Permission: `No permission needed.`)*
- [Search for location targeting tags](operations/tool-targeting-search.json) (POST /tool/targeting/search/)：Search for location targeting tags. *(Permission: `No permission needed.`)*
- [Get recommended interest and action categories](operations/tool-targeting-category-recommend.json) (POST /tool/targeting_category/recommend/)：Get recommended interest and action categories based on historical performance data in the same industries. *(Permission: `No permission needed.`)*
- [Get time zones](operations/tool-timezone.json) (GET /tool/timezone/)：Get time zones. *(Permission: `No permission needed.`)*
- [Get the verification results of a URL](operations/tool-url-validate.json) (GET /tool/url_validate/)：Get the verification results of a URL. *(Permission: `No permission needed.`)*
- [Check Value-Based Optimization eligibility](operations/tool-vbo-status.json) (GET /tool/vbo_status/)：Check Value-Based Optimization eligibility. *(Permission: `No permission needed.`)*
