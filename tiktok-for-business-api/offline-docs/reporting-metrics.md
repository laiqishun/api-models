---
title: Supported Reporting Metrics
description: "Official metric definitions for synchronous/asynchronous basic, audience, SAN, and SKAN reports."
---

# Supported metrics

- Official Doc: https://business-api.tiktok.com/portal/docs?id=1751443967255553

You can use the following metrics in basic reports. Please note that currently, we don't support all metrics available on TikTok Ads Manager. 



# Comparing v1.2 and v1.3 
 The following table outlines the differences **between v1.2 and v1.3 basic report metrics**. 

```xtable
|Changes {20%}|v1.2{30%}|v1.3{40%}|
|---|---|---|
|New metric type | / |<strong>Interactive add-ons metrics</strong><br><strong>LIVE metrics</strong><br><strong>Attribution metrics (SKAN)</strong><br><strong>Offline  metrics</strong><br><strong>Messaging metrics</strong>|
| Attribute metric name | `placement` |  `placement_type`|
| Attribute metric data type | `campaign_id`: number<br> `adgroup_id`: number| `campaign_id`: string <br> `adgroup_id`: string|
|New Attribute metrics | / |`campaign_automation_type`<br>`ad_id_v2`<br>`minis_name`<br>`optimization_event` |
|New Videos metrics | / |`paid_engaged_view`<br>`paid_engagement_engaged_view`<br>`paid_engaged_view_15s`<br>`paid_engagement_engaged_view_15s` |
| New Social metrics | / | `cost_per_consideration`<br>`new_consideration_rate`<br>`new_consideration_size` |
|New App metrics | / | `day7_retention`<br>`cost_per_day7_retention`  <br>`day7_retention_rate` <br>`total_day7_retention` <br>`cost_per_total_day7_retention`<br>`value_per_total_day7_retention`  <br>`total_day7_retention_value`|
| New Website metrics | / | `website_total_find_location`<br>`website_cost_per_find_location`<br>`website_find_location_rate`<br>`website_value_per_find_location`<br>`website_total_find_location_value`<br>`website_total_schedule`<br>`website_cost_per_schedule`<br>`website_schedule_rate`<br>`website_value_per_schedule`<br>`website_total_schedule_value`<br>`website_total_customize_product`<br>`website_cost_per_customize_product`<br>`website_customize_product_rate`<br>`website_value_per_customize_product`<br>`website_total_customize_product_value` |
| New TikTok metrics | / | `onsite_purchases_roas`<br>`onsite_total_purchase`<br>`onsite_cost_per_purchase`<br>`onsite_purchase_rate`<br>`onsite_value_per_purchase`<br>`onsite_total_purchase_value`<br>`onsite_total_checkout_initiation`<br>`onsite_cost_per_checkout_initiation`<br>`onsite_checkout_initiation_rate`<br>`onsite_value_per_checkout_initiation`<br>`onsite_total_checkout_initiation_value`<br>`onsite_total_add_to_cart`<br>`onsite_cost_per_add_to_cart`<br>`onsite_add_to_cart_rate`<br>`onsite_value_per_add_to_cart`<br>`onsite_total_add_to_cart_value`<br>`onsite_total_product_details_page_view`<br>`onsite_cost_per_product_details_page_view`<br>`onsite_product_details_page_view_rate`<br>`onsite_value_per_product_details_page_view`<br>`onsite_total_product_details_page_view_value`<br>`onsite_total_filtered_out_form_submission`<br>`onsite_unique_purchase`<br>`onsite_cost_per_unique_purchase`<br>`onsite_total_purchase_value_day0`<br>`onsite_total_purchase_value_day6`<br>`onsite_total_purchase_value_day13`<br>`onsite_total_purchase_value_calendar_day0`<br>`onsite_total_purchase_value_calendar_day6`<br>`onsite_total_purchase_value_calendar_day13`<br>`onsite_total_purchase_roas_day0`<br>`onsite_total_purchase_roas_day6`<br>`onsite_total_purchase_roas_day13`<br>`onsite_total_purchase_roas_calendar_day0`<br>`onsite_total_purchase_roas_calendar_day6`<br>`onsite_total_purchase_roas_calendar_day13`<br>`onsite_unique_checkout_initiation`<br>`onsite_cost_per_unique_checkout_initiation`<br>`onsite_unique_add_to_cart`<br>`onsite_cost_per_unique_add_to_cart`<br>`onsite_unique_first_launch_conversion_time`<br>`onsite_cost_per_unique_first_launch_conversion_time`<br>`onsite_unique_first_launch`<br>`onsite_cost_per_unique_first_launch`<br>`onsite_unique_non_first_launch`<br>`onsite_cost_per_unique_non_first_launch`<br>`onsite_launch_rate`<br>`onsite_total_non_first_launch`<br>`onsite_cost_per_non_first_launch`<br>`onsite_unique_registration`<br>`onsite_cost_per_unique_registration`<br>`onsite_registration_rate`<br>`onsite_total_registration`<br>`onsite_cost_per_registration`<br>`onsite_unique_ad_impression`<br>`onsite_cost_per_unique_ad_impression`<br>`onsite_ad_impression_rate`<br>`onsite_total_ad_impression`<br>`onsite_cost_per_ad_impression`<br>`onsite_total_ad_impression_value`<br>`onsite_value_per_ad_impression`<br>`onsite_ad_impression_ad_revenue_day0`<br>`onsite_ad_impression_ad_revenue_day6`<br>`onsite_ad_impression_ad_revenue_day13`<br>`onsite_ad_impression_ad_revenue_calendar_day0`<br>`onsite_ad_impression_ad_revenue_calendar_day6`<br>`onsite_ad_impression_ad_revenue_calendar_day13`<br>`onsite_ad_impression_ad_revenue_roas_day0`<br>`onsite_ad_impression_ad_revenue_roas_day6`<br>`onsite_ad_impression_ad_revenue_roas_day13`<br>`onsite_ad_impression_ad_revenue_roas_calendar_day0`<br>`onsite_ad_impression_ad_revenue_roas_calendar_day6`<br>`onsite_ad_impression_ad_revenue_roas_calendar_day13`<br>`onsite_total_purchase_value_day1`<br>`onsite_total_purchase_value_day2`<br>`onsite_total_purchase_value_day3`<br>`onsite_total_purchase_value_day4`<br>`onsite_total_purchase_value_day5`<br>`onsite_total_purchase_value_day20`<br>`onsite_total_purchase_value_day27`<br>`onsite_total_purchase_value_day29`<br>`onsite_total_purchase_roas_day1`<br>`onsite_total_purchase_roas_day2`<br>`onsite_total_purchase_roas_day3`<br>`onsite_total_purchase_roas_day4`<br>`onsite_total_purchase_roas_day5`<br>`onsite_total_purchase_roas_day20`<br>`onsite_total_purchase_roas_day27`<br>`onsite_total_purchase_roas_day29`<br>`onsite_ad_impression_ad_revenue_day1`<br>`onsite_ad_impression_ad_revenue_day2`<br>`onsite_ad_impression_ad_revenue_day3`<br>`onsite_ad_impression_ad_revenue_day4`<br>`onsite_ad_impression_ad_revenue_day5`<br>`onsite_ad_impression_ad_revenue_roas_day1`<br>`onsite_ad_impression_ad_revenue_roas_day2`<br>`onsite_ad_impression_ad_revenue_roas_day3`<br>`onsite_ad_impression_ad_revenue_roas_day4`<br>`onsite_ad_impression_ad_revenue_roas_day5`<br>`onsite_unique_subscribe`<br>`onsite_cost_per_unique_subscribe`<br>`onsite_subscribe_rate`<br>`onsite_total_subscribe`<br>`onsite_cost_per_total_subscribe`<br>`onsite_value_per_subscribe`<br>`onsite_total_subscribe_value`<br>`onsite_subscribe_value_day0`<br>`onsite_subscribe_value_day1`<br>`onsite_subscribe_value_day2`<br>`onsite_subscribe_value_day3`<br>`onsite_subscribe_value_day4`<br>`onsite_subscribe_value_day5`<br>`onsite_subscribe_value_day6`<br>`onsite_subscribe_value_day13`<br>`onsite_subscribe_value_day20`<br>`onsite_subscribe_value_day27`<br>`onsite_subscribe_value_day29`<br>`onsite_ad_impression_ad_revenue_roas`<br>`native_growth_purchase_roas`<br>`native_growth_total_purchase_event_count`<br>`native_growth_unique_purchase`<br>`native_growth_cost_per_unique_purchase`<br>`native_growth_cost_per_purchase`<br>`native_growth_purchase_rate`<br>`native_growth_value_per_purchase`<br>`native_growth_total_purchase_value`<br>`native_growth_purchase_event_count_d0`<br>`native_growth_purchase_value_d0`<br>`native_growth_purchase_value_d1`<br>`native_growth_purchase_value_d2`<br>`native_growth_purchase_value_d3`<br>`native_growth_purchase_value_d4`<br>`native_growth_purchase_value_d5`<br>`native_growth_purchase_value_d6`<br>`native_growth_purchase_value_d13`<br>`native_growth_purchase_value_d20`<br>`native_growth_purchase_value_d27`<br>`native_growth_purchase_value_d29`<br>`native_growth_purchase_value_d31`<br>`native_growth_purchase_roas_d0`<br>`native_growth_purchase_roas_d1`<br>`native_growth_purchase_roas_d2`<br>`native_growth_purchase_roas_d3`<br>`native_growth_purchase_roas_d4`<br>`native_growth_purchase_roas_d5`<br>`native_growth_purchase_roas_d6`<br>`native_growth_purchase_roas_d13`<br>`native_growth_purchase_roas_d20`<br>`native_growth_purchase_roas_d27`<br>`native_growth_purchase_roas_d29`<br>`native_growth_purchase_roas_d31`<br>`native_growth_active_by_conversion_time`<br>`native_growth_cost_per_active_by_conversion_time`<br>`native_growth_active`<br>`native_growth_cost_per_active`<br>`native_growth_unique_launch_app`<br>`native_growth_cost_per_unique_launch_app`<br>`native_growth_launch_rate`<br>`native_growth_total_launch_event_count`<br>`native_growth_cost_per_launch_app`<br>`native_growth_unique_ad_impression_event`<br>`native_growth_cost_per_unique_ad_impression_event`<br>`native_growth_ad_impression_event_rate`<br>`native_growth_total_ad_impression_event_count`<br>`native_growth_cost_per_ad_impression_event`<br>`native_growth_total_ad_impression_value`<br>`native_growth_value_per_ad_impression_event`<br>`native_growth_ad_revenue_roas`<br>`native_growth_ad_revenue_event_count_d0`<br>`native_growth_ad_revenue_value_d0`<br>`native_growth_ad_revenue_value_d1`<br>`native_growth_ad_revenue_value_d2`<br>`native_growth_ad_revenue_value_d3`<br>`native_growth_ad_revenue_value_d4`<br>`native_growth_ad_revenue_value_d5`<br>`native_growth_ad_revenue_value_d6`<br>`native_growth_ad_revenue_value_d13`<br>`native_growth_ad_revenue_value_d20`<br>`native_growth_ad_revenue_value_d27`<br>`native_growth_ad_revenue_value_d29`<br>`native_growth_ad_revenue_value_d31`<br>`native_growth_ad_revenue_roas_d0`<br>`native_growth_ad_revenue_roas_d1`<br>`native_growth_ad_revenue_roas_d2`<br>`native_growth_ad_revenue_roas_d3`<br>`native_growth_ad_revenue_roas_d4`<br>`native_growth_ad_revenue_roas_d5`<br>`native_growth_ad_revenue_roas_d6`<br>`native_growth_ad_revenue_roas_d13`<br>`native_growth_ad_revenue_roas_d20`<br>`native_growth_ad_revenue_roas_d27`<br>`native_growth_ad_revenue_roas_d29`<br>`native_growth_ad_revenue_roas_d31`<br>`native_growth_unique_subscribe_count`<br>`native_growth_cost_per_unique_subscribe`<br>`native_growth_subscribe_rate`<br>`native_growth_total_subscribe_event_count`<br>`native_growth_cost_per_subscribe`<br>`native_growth_value_per_subscribe`<br>`native_growth_total_subscribe_value`<br>`native_growth_subscribe_value_d0`<br>`native_growth_subscribe_value_d1`<br>`native_growth_subscribe_value_d2`<br>`native_growth_subscribe_value_d3`<br>`native_growth_subscribe_value_d4`<br>`native_growth_subscribe_value_d5`<br>`native_growth_subscribe_value_d6`<br>`native_growth_subscribe_value_d13`<br>`native_growth_subscribe_value_d20`<br>`native_growth_subscribe_value_d27`<br>`native_growth_subscribe_value_d29`<br>`native_growth_subscribe_value_d31` |
| New Offline metrics | / | `offline_total_crm_events`<br>`offline_cost_per_crm_event`<br>`offline_crm_event_rate`<br>`offline_value_per_crm_event`<br>`offline_crm_event_value`<br>`offline_preferred_leads`<br>`offline_cost_per_preferred_lead`<br>`offline_preferred_lead_rate`<br>`offline_total_find_location`<br>`offline_cost_per_find_location`<br>`offline_find_location_rate`<br>`offline_value_per_find_location`<br>`offline_total_find_location_value`<br>`offline_total_schedule`<br>`offline_cost_per_schedule`<br>`offline_schedule_rate`<br>`offline_value_per_schedule`<br>`offline_total_schedule_value`<br>`offline_total_customize_product`<br>`offline_cost_per_customize_product`<br>`offline_customize_product_rate`<br>`offline_value_per_customize_product`<br>`offline_total_customize_product_value`<br>`offline_total_custom_events`<br>`offline_cost_per_custom_event`<br>`offline_custom_event_rate`<br>`offline_value_per_custom_event`<br>`offline_total_custom_event_value` |
|New Shop metrics | / | `shop_total_purchase_by_order_submission`<br>`shop_gross_revenue_by_order_submission`<br>`shop_total_items_purchased` |
```

# Regular metrics
<strong>Regular metrics are data for regular campaigns (non-iOS 14 Dedicated Campaign).</strong>

> <span style="color: DodgerBlue">**Note**</span><br>Metrics that have no consumption or are meaningless under the query conditions will be returned as `-` . For example, ad groups under one campaign may have different optimization goals, and query for `result`, `cost_per_result`, `result_rate` (which is based on the optimization goal) at the campaign level is meaningless. 

## Attribute metrics
Attribute metrics, such as ad group names and promotion types, are basic attributes of your campaigns, ad groups, or ads. Attribute metrics are valid only when an ID type of dimension is used.  

```xtable
| Field {25%}| Type{10%}| Description{35%}| Detail{30%}|
|---|---|---|---|
| advertiser_name| string | Advertiser account name|Supported at Advertiser, Campaign, Ad Group, and Ad level.|
| advertiser_id | string | Advertiser account ID | Supported at Advertiser, Campaign, Ad Group, and Ad level.|
| campaign_automation_type | string | Campaign automation type.<br><br>Enum values:<ul><li>`MANUAL`: Manual Campaigns.</li><li>`SMART_PLUS`: Smart+ Campaigns.</li><li>`UPGRADED_SMART_PLUS`: Upgraded Smart+ Campaigns. To learn more about Upgraded Smart+ Campaigns, see [Upgraded Smart+ Campaign](https://business-api.tiktok.com/portal/docs?id=1853452461203458).<ul><li>When `campaign_automation_type` is `UPGRADED_SMART_PLUS`, the returned `ad_id_v2` is the ID of the Upgraded Smart+ Ad.</li></ul></li><li>`UPGRADED_SMART_PLUS_CREATIVE`: Upgraded Smart+ Campaigns. To learn more about Upgraded Smart+ Campaigns, see [Upgraded Smart+ Campaign](https://business-api.tiktok.com/portal/docs?id=1853452461203458).<ul><li>When `campaign_automation_type` is `UPGRADED_SMART_PLUS_CREATIVE`, the returned `ad_id` is the ID of a creative in the Upgraded Smart+ Ad.</li></ul></li></ul> |Supported at Campaign, Ad Group and Ad levels.|
| campaign_name | string | Campaign name | Supported at Campaign, Ad Group and Ad level. |
| campaign_id | string | Campaign ID | Supported at Ad Group and Ad level. |
| objective_type | string | Advertising objective| Supported at Campaign, Ad Group and Ad level. |
| split_test | string | Split test status | Supported at Campaign, Ad Group and Ad level. |
| campaign_budget | string | Campaign budget | Supported at Campaign, Ad Group and Ad level. |
| campaign_dedicate_type | string | Campaign type | iOS14 Dedicated Campaign or regular campaign. Supported at Campaign, Ad Group and Ad level. |
| app_promotion_type | string | App promotion type |Supported at Campaign, Ad Group and Ad level. Enum values: `APP_INSTALL`, `APP_RETARGETING`. <br>`APP_INSTALL` and `APP_RETARGETING` will be returned when `objective_type` is `APP_PROMOTION`. Otherwise, `UNSET` will be returned. |
| adgroup_name | string | Ad group name | Supported at Ad Group and Ad level. |
| adgroup_id | string | Ad group ID | Supported at Ad level. |
| placement_type | string | Placement type | Supported at Ad Group and Ad level. |
| promotion_type | string | Promotion type | It can be app, website, or others. Supported at Ad Group and Ad levels in both synchronous and asynchronous reports. |
| opt_status | string | Automated creative optimization | Supported at Ad Group and Ad level. |
| adgroup_download_url | string | Download URL/Website URL | Supported at Ad Group, and Ad level.|
| profile_image | string | Profile image | Supported at Ad Group and Ad level.|
| dpa_target_audience_type | string | Target audience type for DPA | The Audience that DPA products target. Supported at Ad Group or Ad levels in both synchronous and asynchronous reports. |
| budget | string | Ad group budget | Supported at Ad Group and Ad level. |
| smart_target | string | Optimization goal | Supported at Ad Group and Ad level. |
| pricing_category {-To be deprecated} | string | Billing Event | Supported at Ad Group and Ad level. <br> If you want to retrieve the billing event of your ads, use the new metric `billing_event`. |
| billing_event | string | Billing Event | Supported at Ad Group and Ad level. <br> Example: `"Clicks"`, `"Impression"`. |
| bid_strategy | string | Bid strategy | Supported at Ad Group and Ad level. |
| bid | string | Bid | Supported at Ad Group and Ad level. |
| bid_secondary_goal | string | Bid for secondary goal | Supported at Ad Group and Ad level.|
| aeo_type | string | App Event Optimization Type | Supported at Ad Group and Ad level. (Already supported at Ad Group level, and will be supported at Ad level) |
| ad_name | string | Ad name | Supported at Ad level. |
| ad_id_v2 | string | The types of data you can get include:<ul><li>the ad IDs of Manual Ads.</li><li>the ad IDs of Smart+ Campaigns.</li><li>the ad IDs of Upgraded Smart+ Ads.</li></ul><br><ul><li>You cannot use it together with the dimension `ad_id`, the filter `ad_ids`, or the attribute metric `ad_id`.</li></ul> | Supported at Ad level. |
| ad_id | string | Ad ID | Supported at Ad level. |
| ad_text | string | Ad title | Supported at Ad level. |
| call_to_action | string | Call to action | Supported at Ad level. |
| ad_profile_image | string | Profile image (Ad level) | Supported at Ad level. |
| ad_url | string | URL (Ad level)| Supported at Ad level. |
| tt_app_id | string | TikTok App ID | TikTok App ID, the App ID you used when creating an Ad Group. Supported at Ad Group and Ad level. Returned if the promotion type of one Ad Group is App. |
| tt_app_name | string | TikTok App Name | The name of your TikTok App. Supported at Ad Group and Ad level. Returned if the promotion type of one Ad Group is App. |
| mobile_app_id | string | Mobile App ID | <p>Mobile App ID.</p><p>Examples are, App Store: https://apps.apple.com/us/app/angry-birds/id<b>343200656</b>; Google Play：https://play.google.com/store/apps/details?id=<b>com.rovio.angrybirds</b>.</p>Supported at Ad Group and Ad level. Returned if the promotion type of one Ad Group is App. |
| image_mode | string | Format | Supported at Ad level. |
| currency | string | currency | The currency code, e. g. USD. Note that if you want to use `currency` as metrics, then the `dimensions` field in your request must include `adgroup_id`/`ad_id`/`campaign_id`/`advertiser_id`. |
|is_aco|boolean|Whether the ad is an automated ad or a Smart Creative ad. Set to `True` for an automated ad or Smart Creative ad.|Supported at AUCTION_ADGROUP level.|
|is_smart_creative|boolean|Whether the ad is a Smart Creative ad. |Supported at AUCTION_AD level.|
|minis_name|string|Minis name.<br><br>You can only use this metric along with the dimension `minis_id`.|Supported at Advertiser, Campaign, Ad Group, and Ad levels.|
|optimization_event|string|Optimization event.<br><br>Enum values:<ul><li>`IAA`: Ad revenue value (also known as VBO IAA, which is short for Value-Based Optimization for in-app advertising) for optimizing your revenue from in-app advertising.</li><li>`IAP`: Purchase value (also known as VBO IAP, which is short for Value-Based Optimization for in-app purchases) for maximizing your revenue from in-app purchases.</li><li>`UNSET`: unset.</li></ul>|Supported at Ad Group, and Ad levels.|
```

## Core metrics
Core metrics provide fundamental insights into your advertising performance, covering essential aspects such as cost and impressions.

```xtable
| Field {30%}| Type{10%}| Description{20%}| Detail{40%}|
|---|---|---|---|
| spend | string | Cost | Sum of your total ad spend. |
| billed_cost | string | Net cost | Sum of your total ad spend, excluding ad credit or coupons used. <br> <br><p><span style="color:darkred"><b>Note</b></span>: <ul><li>This metric is only supported in synchronous basic reports.</li></ul>|
| cash_spend | string | Cost Charged by Cash | The estimated amount of money you've spent on your campaign, ad group, or ad during its schedule charged by cash.|
| voucher_spend | string | Cost Charged by Voucher | The estimated amount of money you've spent on your campaign, ad group, or ad during its schedule charged by voucher.  |
| cpc | string | CPC (destination) | Average cost of each click to a specified destination. |
| cpm | string | CPM | Average amount you spent per 1,000 impressions. |
| impressions | string | Impressions | Number of times your ads were shown. |
| gross_impressions | string | Gross Impressions (Includes Invalid Impressions) | Number of times your ads were shown, including invalid impressions. |
| clicks | string | Clicks (destination) | Number of clicks from your ads to a specified destination. |
| ctr | string | CTR (destination) | Percentage of impressions that resulted in a destination click out of all impressions. |
| reach | string | Reach | Number of unique users who saw your ads at least once. |
| cost_per_1000_reached | string | Cost per 1,000 people reached | Average cost to reach 1,000 unique users. |
| frequency | string | Frequency | The average number of times each user saw your ad over a given time period. |
| conversion | string | Conversions | Number of times your ad resulted in the optimization event you selected. |
| cost_per_conversion | string | Cost per conversion | Average amount spent on a conversion. |
| conversion_rate | string | Conversion rate (CVR, clicks) | Percentage of results you received out of all destination clicks on your ads. <br><br><p><span style="color:darkred"><b>Note</b></span>: Starting late October, 2023, the calculation logic for this metric will be updated to be impression-based (the same as `conversion_rate_v2`). To ensure a smooth API integration and avoid disruptions caused by the change in calculation logic, we recommend you switch to using the impression-based metric `conversion_rate_v2` as soon as possible.|
| conversion_rate_v2 | string | Conversion rate (CVR) | Percentage of results you received out of all impressions on your ads. |
| real_time_conversion | string | Conversions by conversion time | Number of times your ad resulted in the optimization event you selected. |
| real_time_cost_per_conversion | string | Cost per conversion by conversion time | Average amount spent on a conversion. |
| real_time_conversion_rate | string | Real-time conversion rate (CVR, clicks) | Percentage of conversions you received out of all destination clicks on your ads. <br> <br><p><span style="color:darkred"><b>Note</b></span>: Starting late October, 2023, the calculation logic for this metric will be updated to be impression-based (the same as `real_time_conversion_rate_v2`). To ensure a smooth API integration and avoid disruptions caused by the change in calculation logic, we recommend you switch to using the impression-based metric `real_time_conversion_rate_v2` as soon as possible.|
| real_time_conversion_rate_v2 | string | Conversion rate (CVR) by conversion time | Percentage of conversions you received out of all impressions on your ads. |
| result | string | Results | Number of times your ad resulted in an intended outcome based on your campaign objective and optimization goal. |
| cost_per_result | string | Cost per result | Average cost per each result from your ads. |
| result_rate | string | Result rate | Percentage of results that happened out of all impressions on your ads. |
| real_time_result | string | Real-time results | Number of times your ad resulted in an intended outcome based on your campaign objective and optimization goal. |
| real_time_cost_per_result | string | Real-time cost per result | Average cost per each result from your ads. |
| real_time_result_rate | string | Real-time result rate | Percentage of results that happened out of all impressions on your ads. |
| secondary_goal_result | string | Deep funnel result | Number of times your ad resulted in an intended outcome based on the deep funnel event you selected. |
| cost_per_secondary_goal_result | string | Cost per deep funnel result | Average cost per each deep funnel result from your ads. |
| secondary_goal_result_rate | string | Deep funnel result rate | Percentage of deep funnel results out of total impressions on your ads. |
```

## Interaction metrics
Interaction metrics measure how people interact with your ads.

### Videos metrics 
Videos metrics measure performance related to video content views on TikTok.

```xtable
| Field {30%}| Type{10%}| Description{20%}| Detail{40%}|
|---|---|---|---|
| Video views |   |   |   |
#| video_play_actions | string | Video views | Number of times your video started to play. For each video impression, plays are counted separately and replays are excluded. |
#| video_watched_2s | string | 2-second video views | Number of times your video was played for at least 2 seconds. For each video impression, plays are counted separately and replays are excluded. |
#| video_watched_6s | string | 6-second video views | Number of times your video was played for at least 6 seconds. For each video impression, plays are counted separately and replays are excluded. |
#| video_views_p25 | string | Video views at 25% | Number of times your video was played at least 25% of its length. For each impression, views are counted separately and replays are excluded. |
#| video_views_p50 | string | Video views at 50% | Number of times your video was played at least 50% of its length. For each impression, views are counted separately and replays are excluded. |
#| video_views_p75 | string | Video views at 75% | Number of times your video was played at least 75% of its length. For each impression, views are counted separately and replays are excluded. |
#| video_views_p100 | string | Video views at 100% | Number of times your video was played 100% of its length. For each impression, views are counted separately and replays are excluded. |
#| average_video_play | string | Average play time per video view | Average time your video was played per single video view, including any time spent replaying the video. |
#| average_video_play_per_user | string | Average play time per user | Average time your video was played per user, including any time spent replaying the video. |
| Focus views |   |   |   |
#| engaged_view | string | 6-second focused views | Number of times your video was played for at least 6 seconds, played in full if it is less than 6 seconds, or received at least 1 engagement within the first 6 seconds. |
#| paid_engaged_view | string | 6-second focused views (paid views) | Number of times your video was played for at least 6 seconds, or played in full if it is less than 6 seconds. For each video impression, plays are counted separately and replays are excluded. <br><br><p><span style="color:darkred"><b>Note</b></span>: If you want to use this metric, you can specify any of the following dimension groupings in the `dimensions` field of the request: <ul><li>one ID dimension ( `advertiser_id`, `campaign_id`, `adgroup_id`, or `ad_id`) </li><li>one ID dimension + `stat_time_day` </li></ul>|
#| paid_engagement_engaged_view | string | 6-second focused views (paid interactions) | The number of times your video received at least one positive interaction (likes, shares, follows, or clicks) without being viewed for 6 seconds. This metric is only available for advertisers using focused view products. For each video impression, paid interactions are counted separately and replays are excluded. <br><br><p><span style="color:darkred"><b>Note</b></span>: If you want to use this metric, you can specify any of the following dimension groupings in the `dimensions` field of the request: <ul><li>one ID dimension ( `advertiser_id`, `campaign_id`, `adgroup_id`, or `ad_id`) </li><li>one ID dimension + `stat_time_day` </li></ul>|
#| engaged_view_15s | string | 15-second focused views | Number of times your video was played for at least 15 seconds, played in full if it is less than 15 seconds, or received at least 1 engagement within the first 15 seconds. |
#| paid_engaged_view_15s | string | 15-second focused views (paid views) | The number of times your video was viewed for at least 15 seconds, or viewed in full if it is less than 15 seconds long. For each video impression, plays are counted separately and replays are excluded. This metric is only available for advertisers using focused view products. <br><br><p><span style="color:darkred"><b>Note</b></span>: If you want to use this metric, you can specify any of the following dimension groupings in the `dimensions` field of the request: <ul><li>one ID dimension ( `advertiser_id`, `campaign_id`, `adgroup_id`, or `ad_id`) </li><li>one ID dimension + `stat_time_day` </li></ul>|
#| paid_engagement_engaged_view_15s | string | 15-second focused views (paid interactions) | The number of times your video received at least one positive interaction (likes, shares, follows, or clicks) without being viewed for 15 seconds. This metric is only available for advertisers using focused view products. For each video impression, paid interactions are counted separately and replays are excluded. <br><br><p><span style="color:darkred"><b>Note</b></span>: If you want to use this metric, you can specify any of the following dimension groupings in the `dimensions` field of the request: <ul><li>one ID dimension ( `advertiser_id`, `campaign_id`, `adgroup_id`, or `ad_id`) </li><li>one ID dimension + `stat_time_day` </li></ul>|
```

### Clicks metrics 
Clicks metrics measure the number of clicks generated by ads, including interactions with various components like buttons and anchors.
```xtable
| Field {25%}| Type{10%}| Description{25%}| Detail{40%}|
|---|---|---|---|
| engagements | string | Clicks (all) | Number of clicks from your ads. This includes clicks that lead to destination as well as those for social and interaction purposes. |
| engagement_rate | string | CTR (all) | Percentage of impressions that resulted in a click out of all impressions. |
| clicks_on_music_disc | string | Sound clicks | Number of clicks on the sound associated with your ad during the ad impression. |
| duet_clicks | string | Duet button clicks | Number of clicks on the "Duet" button. |
| stitch_clicks | string | Stitch button clicks | Number of clicks on the "Stitch" button. |
| sound_usage_clicks | string | Use sound button clicks | Number of clicks on the "Use sound" button. |
| anchor_clicks | string | Anchor clicks | Number of clicks on ad anchors. |
| anchor_click_rate | string | Anchor click rate | Percentage of anchor clicks out of all impressions on your ads. |
| clicks_on_hashtag_challenge | string | Hashtag clicks | Number of clicks on the hashtag challenge associated with your ad during the ad impression. |
```

### Social metrics 
Social metrics measure social interactions with ads, such as follows, likes, comments, and shares.

```xtable
| Field {25%}| Type{10%}| Description{25%}| Detail{40%}|
|---|---|---|---|
| follows | string | Paid follows | Number of follows to the associated profile during the ad impression. |
| likes | string | Paid likes | Number of times your ad was liked during the ad impression. |
| comments | string | Paid comments | Number of comments sent on your ad during the ad impression. |
| shares | string | Paid shares | Number of shares of your ad during the ad impression. |
| profile_visits | string | Paid profile visits | Number of visits to the associated profile during the ad impression. |
| profile_visits_rate | string | Paid profile visit rate | Percentage of profile visits from ads out of all impressions on your ads. |
| tt_playlist_visit |string|Playlist page visit|The number of playlist page visits the paid ad drove during the campaign.|
| tt_playlist_visit_rate |string|Playlist page visit rate|The rate of playlist page visits per impression the paid ad drove during the campaign.|
| cost_per_consideration | string | Cost per consideration | Average cost per consideration audience from your ad. <br><br><p><span style="color:darkred"><b>Note</b></span>: If you want to use this metric, you can specify any of the following dimension groupings in the `dimensions` field of the request: <ul><li>one ID dimension ( `advertiser_id`, `campaign_id`, `adgroup_id`, `ad_id` , or `ad_id_v2` )</li><li>one ID dimension + `stat_time_day`</li></ul></p> |
| new_consideration_rate | string | New consideration rate | Percentage of consideration audience acquired from all ad impressions. <br><br><p><span style="color:darkred"><b>Note</b></span>: If you want to use this metric, you can specify any of the following dimension groupings in the `dimensions` field of the request: <ul><li>one ID dimension ( `advertiser_id`, `campaign_id`, `adgroup_id`, `ad_id` , or `ad_id_v2` )</li><li>one ID dimension + `stat_time_day`</li></ul></p> |
| new_consideration_size | string | New consideration size | Number of acquired consideration audience your ad resulted in. <br><br><p><span style="color:darkred"><b>Note</b></span>: If you want to use this metric, you can specify any of the following dimension groupings in the `dimensions` field of the request: <ul><li>one ID dimension ( `advertiser_id`, `campaign_id`, `adgroup_id`, `ad_id` , or `ad_id_v2` )</li><li>one ID dimension + `stat_time_day`</li></ul></p> |
```

### LIVE metrics 
LIVE metrics measure viewer engagement during live sessions, capturing metrics such as views and clicks.
```xtable
| Field {25%}| Type{10%}| Description{25%}| Detail{40%}|
|---|---|---|---|
| live_views | string | LIVE views | Number of times your LIVE was viewed from an ad. Revisits are counted. |
| live_unique_views | string | LIVE unique views | Number of unique users who saw your LIVE at least once from an ad. |
| live_effective_views | string | 10-second LIVE views | Number of times your LIVE was viewed for at least 10 seconds from an ad. Revisits are counted. |
| live_product_clicks | string | LIVE Product Clicks | Number of time viewers clicked a product and viewed its details page during your LIVE. |
```

### Image metrics 
Image metrics measure the performance of images in Carousel Ads. 
```xtable
| Field {25%}| Type{10%}| Description{25%}| Detail{40%}|
|---|---|---|---|
| single_image_impressions | string | Single image impression | Only supported for the `image_id` dimension. <br> <br>The number of times an image of the carousel ad appeared on screen. |
| single_image_impression_rate | string | Single image showrate | Only supported for the `image_id` dimension. <br> <br>The percentage of times the image appeared on screen out of all impressions of the ad. |
| single_image_ctr| string | Single image CTR | Only supported for the `image_id` dimension. <br> <br>The percentage of clicks people performed on the image out of all impressions of the image. |
```

### Interactive add-ons metrics 
Interactive add-ons metrics measure the effectiveness of Interactive Add-ons used in ads.

```xtable
| Field {27%}| Type{10%}| Description{23%}| Detail{40%}|
|---|---|---|---|
| interactive_add_on_impressions | string | Interactive Add-on impressions | Number of times your Interactive Add-on was shown. |
| interactive_add_on_destination_clicks | string | Interactive Add-on destination clicks | Number of clicks from an Interactive Add-on to a specified destination. |
| interactive_add_on_activity_clicks | string | Interactive Add-on activity clicks | Number of interactive activity clicks in an Interactive Add-on. |
| interactive_add_on_option_a_clicks | string | Interactive Add-on option A clicks | Number of clicks on option A in an Interactive Add-on. |
| interactive_add_on_option_b_clicks | string | Interactive Add-on option B clicks | Number of clicks on option B in an Interactive Add-on. |
| countdown_sticker_recall_clicks | string | Countdown sticker recall clicks | Number of clicks on a reminder from the countdown sticker to a specified destination. |
```

### Instant experience metrics 
Instant experience metrics measure performance related to viewing or playing Instant Experiences.  
```xtable
| Field {25%}| Type{10%}| Description{25%}| Detail{40%}|
|---|---|---|---|
| ix_page_duration_avg | string | Instant experience average view time | Average time your Instant Experience was shown. |
| ix_page_viewrate_avg | string | Instant experience average view percentage | Average percentage of content on your Instant Experience that was viewed. |
| ix_video_views | string | Instant experience video views | Number of times your Instant Experience video was played. Replays are excluded. |
| ix_video_views_p25 | string | Instant experience video views at 25% | Number of times your Instant Experience video was played at least 25% of its length. Replays are excluded. |
| ix_video_views_p50 | string | Instant experience video views at 50% | Number of times your Instant Experience video was played at least 50% of its length. Replays are excluded. |
| ix_video_views_p75 | string | Instant experience video views at 75% | Number of times your Instant Experience video was played at least 75% of its length. Replays are excluded. |
| ix_video_views_p100 | string | Instant experience video views at 100% | Number of times your Instant Experience video was played 100% of its length. Replays are excluded. |
| ix_average_video_play | string | Average Instant experience video view time | Average time your instant experience video was played in a single video view, including any time spent replaying the video. |
```

## Conversions metrics
Conversions metrics measure the conversion events in different channels, such as App, Website, and Offline.

### App metrics 
App metrics measure actions taken in relation to mobile apps, such as installations and registrations attributed to ads. 

```xtable
| Field {34%}| Type{8%}| Description{20%}| Detail{38%}|
|---|---|---|---|
|App install by conversion time | | When a user installs your app.| |
#|real_time_app_install | string | App installs by conversion time| The number of times your mobile app was installed that were recorded as app events and attributed to your ads. (The total count is based on when the conversion actually happened.) |
#|real_time_app_install_cost | string | Cost per app install by conversion time | The average cost for each app install event. (The total count is based on when the conversion actually happened.) |
|App install| | | |
#| app_install | string | App install | The number of times your mobile app was installed that were recorded as app events and attributed to your ads. (The total count is calculated based on the time each ad impression occurred.) |
#| cost_per_app_install | string | Cost per app install | The average cost for each app install event. (The total count is calculated based on the time each ad impression occurred.) |
|Registration||||
#| registration | string | Unique registrations (app) | The number of unique app registration actions attributed to your ads. |
#| cost_per_registration | string | Unique cost per registration (app) | The average cost per unique app registration action attributed to your ads. |
#| registration_rate | string | Unique registration rate (app) | The percentage of app registration actions from all app installs attributed to your ads. |
#| total_registration | string | Registrations (app) | The number of app registration actions attributed to your ads. |
#| cost_per_total_registration | string | Cost per registration (app) | The average cost per app registration action attributed to your ads. |
| Purchase  | | |<p><span style="color:darkred"><b>Note</b></span>: If you want to use Purchase metrics, you can specify any of the following dimension groupings in the dimensions field of the request:<ul><li>one ID dimension ( `advertiser_id`, `campaign_id`, `adgroup_id`, or `ad_id`) </li><li>one ID dimension + `stat_time_day`</li></ul>  |
#| purchase | string | Unique purchases (app) | The number of unique app purchase actions attributed to your ads. |
#| cost_per_purchase | string | Unique cost per purchase (app) | The average cost per unique app purchase action attributed to your ads. |
#| purchase_rate | string | Unique purchase rate (app) | The percentage of app purchase actions from all app installs attributed to your ads. |
#| total_purchase | string | Purchases (app) | The number of app purchase actions attributed to your ads. |
#| cost_per_total_purchase | string | Cost per purchase (app) | The average cost per app purchase action attributed to your ads. |
#| value_per_total_purchase | string | Value per purchase (app) | The average value per app purchase action attributed to your ads. |
#| total_purchase_value | string | Purchase value (app) | The total value of app purchase actions attributed to your ads. |
#| total_active_pay_roas | string | Purchase ROAS (app) | The return on ad spend (ROAS) from app purchase actions. |
#| total_purchase_roas_day0 | string | Day 0 purchase ROAS | Total return on ad spend (ROAS) from purchase actions within 24 hours of app install. |
#| total_purchase_roas_day2 | string | Day 2 purchase ROAS | Total return on ad spend (ROAS) from purchase actions within 72 hours of app install. |
#| total_purchase_roas_day6 | string | Day 6 purchase ROAS | Total return on ad spend (ROAS) from purchase actions within 168 hours of app install. |
#| total_purchase_value_day0 | string | Day 0 purchase value | Total value of all purchase actions within 24 hours of app install. |
#| total_purchase_value_day2 | string | Day 2 purchase value | Total value of all purchase actions within 72 hours of app install. |
#| total_purchase_value_day6 | string | Day 6 purchase value | Total value of all purchase actions within 168 hours of app install. |
| Add to Cart   | | | |
#| app_event_add_to_cart | string | Unique adds to cart (app) | The number of unique app add to cart actions attributed to your ads. |
#| cost_per_app_event_add_to_cart | string | Unique cost per add to cart (app) | The average cost per unique app add to cart action attributed to your ads. |
#| app_event_add_to_cart_rate | string | Unique add to cart rate (app) | The percentage of app add to cart actions from all app installs attributed to your ads. |
#| total_app_event_add_to_cart | string | Adds to cart (app) | The number of app add to cart actions attributed to your ads. |
#| cost_per_total_app_event_add_to_cart | string | Cost per add to cart (app) | The average cost per app add to cart action attributed to your ads. |
#| value_per_total_app_event_add_to_cart | string | Value per add to cart (app) | The average value per app add to cart action attributed to your ads. |
#| total_app_event_add_to_cart_value | string | Add to cart value (app) | The total value of app add to cart actions attributed to your ads. |
| Checkout  | | | |
#| checkout | string | Unique checkouts (app) | The number of unique app checkout actions attributed to your ads. |
#| cost_per_checkout | string | Unique cost per checkout (app) | The average cost per unique app checkout action attributed to your ads. |
#| checkout_rate | string | Unique checkout rate (app) | The percentage of app checkout actions from all app installs attributed to your ads. |
#| total_checkout | string | Checkouts (app) | The number of app checkout actions attributed to your ads. |
#| cost_per_total_checkout | string | Cost per checkout (app) | The average cost per app checkout action attributed to your ads. |
#| value_per_checkout | string | Value per checkout (app) | The average value per app checkout action attributed to your ads. |
#| total_checkout_value | string | Checkout value (app) | The total value of app checkout actions attributed to your ads. |
| View Content   | | | |
#| view_content | string | Unique content views (app) | The number of unique app view content actions attributed to your ads. |
#| cost_per_view_content | string | Unique cost per content view (app) | The average cost per unique app view content action attributed to your ads. |
#| view_content_rate | string | Unique content view rate (app) | The percentage of app view content actions from all app installs attributed to your ads. |
#| total_view_content | string | Content views (app) | The number of app view content actions attributed to your ads. |
#| cost_per_total_view_content | string | Cost per content view (app) | The average cost per app view content action attributed to your ads. |
#| value_per_total_view_content | string | Value per content view (app) | The average value per app view content action attributed to your ads. |
#| total_view_content_value | string | Content view value (app) | The total value of app view content actions attributed to your ads. |
| Day 1 retention | | | |
#| next_day_open | string | Unique Day 1 retentions | Number of unique Day 1 retentions attributed to your ads. |
#| cost_per_next_day_open | string | Cost per unique Day 1 retention | Average cost per unique Day 1 retention.|
#| next_day_open_rate | string | Day 1 retention rate (%) | Percentage of unique Day 1 retentions out of all app install events. |
#| total_next_day_open | string | Day 1 retentions | Number of Day 1 retentions attributed to your ads.|
#| cost_per_total_next_day_open | string | Cost per Day 1 retention | Average cost per Day 1 retention. |
| Day 7 retention | | |When a user launches your app the 7th day after installing it. <br><br><p><span style="color:darkred"><b>Note</b></span>: If you want to use Day 7 retention metrics, you can specify any of the following dimension groupings in the `dimensions` field of the request: <ul><li>one ID dimension ( `advertiser_id`, `campaign_id`, `adgroup_id`, or `ad_id`) </li><li>one ID dimension + `stat_time_day`</li><li>one ID dimension + `stat_time_day` + `ad_type` </li><li>one ID dimension + `ad_type`</li><li>`stat_time_day` + `ad_type`</li><li>`ad_type` only</li></ul> |
#| day7_retention | string | Unique Day 7 retentions | Number of unique Day 7 retentions from your mobile app counted as app events and attributed to your ads. |
#| cost_per_day7_retention | string | Cost per unique Day 7 retention | Average cost per unique Day 7 retention attributed to your ad. |
#| day7_retention_rate | string | Day 7 retention rate (%) | Percentage of Day 7 retentions out of all app install events. |
#| total_day7_retention | string | Day 7 retentions | Total number of Day 7 retentions from your mobile app counted as app events and attributed to your ads. |
#| cost_per_total_day7_retention | string | Cost per Day 7 retention | Average cost per Day 7 retention attributed to your ad. |
#| value_per_total_day7_retention | string | Value per Day 7 retention | Average value per Day 7 retention attributed to your ad. |
#| total_day7_retention_value | string | Day 7 retention value | Total value returned from all Day 7 retentions. |
| Add payment info  | | | |
#| add_payment_info | string | Unique payment info adds (app) | The number of unique app add payment info actions attributed to your ads. |
#| cost_per_add_payment_info | string | Unique cost per payment info add (app) | The average cost per unique app add payment info action attributed to your ads. |
#| add_payment_info_rate | string | Unique payment info add rate (app) | The percentage of app add payment info actions from all app installs attributed to your ads. |
#| total_add_payment_info | string | Payment info adds (app) | The number of app add payment info actions attributed to your ads. |
#| cost_total_add_payment_info | string | Cost per payment info add (app) | The average cost per app add payment info action attributed to your ads. |
| Add to wishlist | | | |
#| add_to_wishlist | string | Unique adds to wishlist (app) | The number of unique app add to wishlist actions attributed to your ads. |
#| cost_per_add_to_wishlist | string | Unique cost per add to wishlist (app) | The average cost per unique app add to wishlist action attributed to your ads. |
#| add_to_wishlist_rate | string | Unique add to wishlist rate (app) | The percentage of app add to wishlist actions from all app installs attributed to your ads. |
#| total_add_to_wishlist | string | Adds to wishlist (app) | The number of app add to wishlist actions attributed to your ads. |
#| cost_per_total_add_to_wishlist | string | Cost per add to wishlist (app) | The average cost per app add to wishlist action attributed to your ads. |
#| value_per_total_add_to_wishlist | string | Value per add to wishlist (app) | The average value per app add to wishlist action attributed to your ads. |
#| total_add_to_wishlist_value | string | Add to wishlist value (app) | The total value of app add to wishlist actions attributed to your ads. |
| Launch app  | | | |
#| launch_app | string | Unique app launches (app) | The number of unique launch app actions attributed to your ads. 
#| cost_per_launch_app | string | Unique cost per app launch (app) | The average cost per unique launch app action attributed to your ads. |
#| launch_app_rate | string | Unique app launch rate (app) | The percentage of launch app actions from all app installs attributed to your ads. |
#| total_launch_app | string | App launches (app) | The number of launch app actions attributed to your ads. |
#| cost_per_total_launch_app | string | Cost per app launch (app) | The average cost per launch app action attributed to your ads. |
| Complete tutorial  | | | |
#| complete_tutorial | string | Unique tutorials completed (app) | The number of unique app complete tutorial actions attributed to your ads. |
#| cost_per_complete_tutorial | string | Unique cost per complete tutorial (app) | The average cost per unique app complete tutorial action attributed to your ads. |
#| complete_tutorial_rate | string | Unique tutorial completion rate (app) | The percentage of app complete tutorial actions from all app installs attributed to your ads. |
#| total_complete_tutorial | string | Tutorials completed (app) | The number of app complete tutorial actions attributed to your ads. |
#| cost_per_total_complete_tutorial | string | Cost per complete tutorial (app) | The average cost per app complete tutorial action attributed to your ads. |
#| value_per_total_complete_tutorial | string | Value per complete tutorial (app) | The average value per app complete tutorial action attributed to your ads. |
#| total_complete_tutorial_value | string | Tutorial completion value (app) | The total value of app complete tutorial actions attributed to your ads. |
| Create group| | | |
#| create_group | string | Unique groups created (app) | The number of unique app create group actions attributed to your ads. |
#| cost_per_create_group | string | Unique cost per group created (app) | The average cost per unique app create group action attributed to your ads. |
#| create_group_rate | string | Unique group creation rate (app) | The percentage of app create group actions from all app installs attributed to your ads. |
#| total_create_group | string | Groups created (app) | The number of app create group actions attributed to your ads. |
#| cost_per_total_create_group | string | Cost per group created (app) | The average cost per app create group action attributed to your ads. |
#| value_per_total_create_group | string | Value per group created (app) | The average value per app create group action attributed to your ads. |
#| total_create_group_value | string | Group creation value (app) | The total value of app create group actions attributed to your ads. |
| Join group | | | |
#| join_group | string | Unique group joins (app) | The number of unique app join group actions attributed to your ads. |
#| cost_per_join_group | string | Unique cost per group join (app) | The average cost per unique app join group action attributed to your ads. |
#| join_group_rate | string | Unique group joining rate (app) | The percentage of app join group actions from all app installs attributed to your ads. |
#| total_join_group | string | Group joins (app) | The number of app join group actions attributed to your ads. |
#| cost_per_total_join_group | string | Cost per group join (app) | The average cost per app join group action attributed to your ads. |
#| value_per_total_join_group | string | Value per group join (app) | The average value per app join group action attributed to your ads. |
#| total_join_group_value | string | Group joining value (app) | The total value of app join group actions attributed to your ads. |
| Create role  | | | |
#| create_gamerole | string | Unique roles created (app) | The number of unique app create role actions attributed to your ads. |
#| cost_per_create_gamerole | string | Unique cost per role created (app) | The average cost per unique app create role action attributed to your ads. |
#| create_gamerole_rate | string | Unique role creation rate (app) | The percentage of app create role actions from all app installs attributed to your ads. |
#| total_create_gamerole | string | Roles created (app) | The number of app create role actions attributed to your ads. |
#| cost_per_total_create_gamerole | string | Cost per role created (app) | The average cost per app create role action attributed to your ads. |
#| value_per_total_create_gamerole | string | Value per role created (app) | The average value per app create role action attributed to your ads. |
#| total_create_gamerole_value | string | Role creation value (app) | The total value of app create role actions attributed to your ads. |
| Spend credit  | | | |
#| spend_credits | string | Unique credit spends (app) | The number of unique app spend credit actions attributed to your ads. |
#| cost_per_spend_credits | string | Unique cost per credit spend (app) | The average cost per unique app spend credit action attributed to your ads. |
#| spend_credits_rate | string | Unique credit spend rate (app) | The percentage of app spend credit actions from all app installs attributed to your ads. |
#| total_spend_credits | string | Credit spends (app) | The number of app spend credit actions attributed to your ads. |
#| cost_per_total_spend_credits | string | Cost per credit spend (app) | The average cost per app spend credit action attributed to your ads. |
#| value_per_total_spend_credits | string | Value per credit spend (app) | The average value per app spend credit action attributed to your ads. |
#| total_spend_credits_value | string | Credit spend value (app) | The total value of app spend credit actions attributed to your ads. |
| Achieve level  | | | |
#| achieve_level | string | Unique levels achieved (app) | The number of unique app achieve level actions attributed to your ads. |
#| cost_per_achieve_level | string | Unique cost per unique level achieved (app) | The average cost per unique app achieve level action attributed to your ads. |
#| achieve_level_rate | string | Unique level achievement rate (app) | The percentage of app achieve level actions from all app installs attributed to your ads. |
#| total_achieve_level | string | Levels achieved (app) | The number of app achieve level actions attributed to your ads. |
#| cost_per_total_achieve_level | string | Cost per level achieved (app) | The average cost per app achieve level action attributed to your ads. |
#| value_per_total_achieve_level | string | Value per level achieved (app) | The average value per app achieve level action attributed to your ads. |
#| total_achieve_level_value | string | Level achievement value (app) | The total value of app achieve level actions attributed to your ads. |
| Unlock achievement | | | |
#| unlock_achievement | string | Unique achievements unlocked (app) | The number of unique app unlock achievement actions attributed to your ads. |
#| cost_per_unlock_achievement | string | Unique cost per achievement unlocked (app) | The average cost per unique app unlock achievement action attributed to your ads. |
#| unlock_achievement_rate | string | Unique unlocked achievement rate (app) | The percentage of app unlock achievement actions from all app installs attributed to your ads. |
#| total_unlock_achievement | string | Achievements unlocked (app) | The number of app unlock achievement actions attributed to your ads. |
#| cost_per_total_unlock_achievement | string | Cost per achievement unlocked (app) | The average cost per app unlock achievement action attributed to your ads. |
#| value_per_total_unlock_achievement | string | Value per achievement unlocked (app) | The average value per app unlock achievement action attributed to your ads. |
#| total_unlock_achievement_value | string | Unlocked achievement value (app) | The total value of app unlock achievement actions attributed to your ads. |
| Generate lead | | | |
#| sales_lead | string | Unique leads generated (app) | The number of unique app generate lead actions attributed to your ads. |
#| cost_per_sales_lead | string | Unique cost per lead generated (app) | The average cost per unique app generate lead action attributed to your ads. |
#| sales_lead_rate | string | Unique lead generation rate (app) | The percentage of app generate lead actions from all app installs attributed to your ads. |
#| total_sales_lead | string | Leads generated (app) | The number of app generate lead actions attributed to your ads. |
#| cost_per_total_sales_lead | string | Cost per lead generated (app) | The average cost per app generate lead action attributed to your ads. |
#| value_per_total_sales_lead | string | Value per lead generated (app) | The average value per app generate lead action attributed to your ads. |
#| total_sales_lead_value | string | Lead generation value (app) | The total value of app generate lead actions attributed to your ads. |
| In-app ad click | | | |
#| in_app_ad_click | string | Unique in-app ad clicks (app) | The number of unique in-app ad clicks attributed to your ads. |
#| cost_per_in_app_ad_click | string | Unique cost per in-app ad click (app) | The average cost per unique in-app ad click attributed to your ads. |
#| in_app_ad_click_rate | string | In-app ad click rate (app) | The percentage of in-app ad clicks from all app installs attributed to your ads. |
#| total_in_app_ad_click | string | In-app ad clicks (app) | The number of in-app ad clicks attributed to your ads. |
#| cost_per_total_in_app_ad_click | string | Cost per in-app ad click (app) | The average cost per in-app ad click attributed to your ads. |
#| value_per_total_in_app_ad_click | string | Value per in-app ad click (app) | The average value per in-app ad click attributed to your ads. |
#| total_in_app_ad_click_value | string | In-app ad click value (app) | The total value of in-app ad clicks attributed to your ads. |
| In-app ad impression | | | |
#| in_app_ad_impr | string | Unique in-app ad impressions (app) | The number of unique in-app ad impressions attributed to your ads. |
#| cost_per_in_app_ad_impr | string | Unique cost per in-app ad impression (app) | The average cost per unique in-app ad impression attributed to your ads. |
#| in_app_ad_impr_rate | string | In-app ad impression rate (app) | The percentage of in-app ad impressions from all app installs attributed to your ads. |
#| total_in_app_ad_impr | string | In-app ad impressions (app) | The number of in-app ad impressions attributed to your ads. |
#| cost_per_total_in_app_ad_impr | string | Cost per in-app ad impression (app) | The average cost per in-app ad impression attributed to your ads. |
#| value_per_total_in_app_ad_impr | string | Value per in-app ad impression (app) | The average value per in-app ad impression attributed to your ads. |
#| total_in_app_ad_impr_value | string | In-app ad impression value (app) | The total value of in-app ad impressions attributed to your ads. |
| Loan apply | | | |
#| loan_apply | string | Unique loan applications (app) | The number of unique app loan application actions attributed to your ads. |
#| cost_per_loan_apply | string | Unique cost per loan application (app) | The average cost per unique app loan application action attributed to your ads. |
#| loan_apply_rate | string | Unique loan application rate (app) | The percentage of app loan application actions from all app installs attributed to your ads. |
#| total_loan_apply | string | Loan applications (app) | The number of app loan application actions attributed to your ads. |
#| cost_per_total_loan_apply | string | Cost per loan application (app) | The average cost per app loan application action attributed to your ads. |
| Loan approval | | | |
#| loan_credit | string | Unique loan approvals (app) | The number of unique app loan approval actions attributed to your ads. |
#| cost_per_loan_credit | string | Unique cost per loan approval (app) | The average cost per unique app loan approval action attributed to your ads. |
#| loan_credit_rate | string | Unique loan approval rate (app) | The percentage of app loan approval actions from all app installs attributed to your ads. |
#| total_loan_credit | string | Loan approvals (app) | The number of app loan approval actions attributed to your ads. |
#| cost_per_total_loan_credit | string | Cost per loan approval (app) | The average cost per app loan approval action attributed to your ads. |
| Loan disbursal | | | |
#| loan_disbursement | string | Unique loan disbursals (app) | The number of unique app loan disbursal actions attributed to your ads. |
#| cost_per_loan_disbursement | string | Unique cost per loan disbursal (app) | The average cost per unique app loan disbursal action attributed to your ads. |
#| loan_disbursement_rate | string | Unique loan disbursal rate (app) | The percentage of app loan disbursal actions from all app installs attributed to your ads. |
#| total_loan_disbursement | string | Loan disbursals (app) | The number of app loan disbursal actions attributed to your ads. |
#| cost_per_total_loan_disbursement | string | Cost per loan disbursal (app) | The average cost per app loan disbursal action attributed to your ads. |
| Login | | | |
#| login | string | Unique logins (app) | The number of unique app login actions attributed to your ads. |
#| cost_per_login | string | Unique cost per login (app) | The average cost per unique app login action attributed to your ads. |
#| login_rate | string | Unique login rate (app) | The percentage of app login actions from all app installs attributed to your ads. |
#| total_login | string | Logins (app) | The number of app login actions attributed to your ads. |
#| cost_per_total_login | string | Cost per login (app) | The average cost per app login action attributed to your ads. |
| Rate | | | |
#| ratings | string | Unique ratings (app) | The number of unique app rate actions attributed to your ads. |
#| cost_per_ratings | string | Unique cost per rating (app) | The average cost per unique app rate action attributed to your ads. |
#| ratings_rate | string | Unique rate rate (%) | The percentage of unique rate events out of all app install events. |
#| total_ratings | string | Ratings (app) | The number of app rate actions attributed to your ads. |
#| cost_per_total_ratings | string | Cost per rating (app) | The average cost per app rate action attributed to your ads. |
#| value_per_total_ratings | string | Value per rating (app) | The average value per app rate action attributed to your ads. |
#| total_ratings_value | string | Rating value (app) | The total value of app rate actions attributed to your ads. |
| Search | | | |
#| search | string | Unique searches (app) | The number of unique app search actions attributed to your ads. |
#| cost_per_search | string | Unique cost per search (app) | The average cost per unique app search action attributed to your ads. |
#| search_rate | string | Unique search rate (app) | The percentage of app search actions from all app installs attributed to your ads. |
#| total_search | string | Searches (app) | The number of app search actions attributed to your ads. |
#| cost_per_total_search | string | Cost per search (app) | The average cost per app search action attributed to your ads. |
| Start trial | | | |
#| start_trial | string | Unique trial started (app) | The number of unique app start trial actions attributed to your ads. |
#| cost_per_start_trial | string | Unique cost per trial started (app) | The average cost per unique app start trial action attributed to your ads. |
#| start_trial_rate | string | Unique trial start rate (app) | The percentage of app start trial actions from all app installs attributed to your ads. |
#| total_start_trial | string | Trials started (app) | The number of app start trial actions attributed to your ads. |
#| cost_per_total_start_trial | string | Cost per trial started (app) | The average cost per app start trial action attributed to your ads. |
| Subscribe | | | |
#| subscribe | string | Unique subscriptions (app) | The number of unique app subscribe actions attributed to your ads. |
#| cost_per_subscribe | string | Unique cost per subscription (app) | The average cost per unique app subscribe action attributed to your ads. |
#| subscribe_rate | string | Unique subscription rate (app) | The percentage of app subscribe actions from all app installs attributed to your ads. |
#| total_subscribe | string | Subscriptions (app) | The number of app subscribe actions attributed to your ads. |
#| cost_per_total_subscribe | string | Cost per subscription (app) | The average cost per app subscribe action attributed to your ads. |
#| value_per_total_subscribe | string | Value per subscription (app) | The average value per app subscribe action attributed to your ads. |
#| total_subscribe_value | string | Subscription value (app) | The total value of app subscribe actions attributed to your ads. |
| Custom event | | | When someone performs a custom event in your app. |
#| unique_custom_app_events | string | Unique custom events (app) | The number of unique custom app events attributed to your ads. |
#| cost_per_unique_custom_app_event | string | Cost per unique custom event (app) | The average cost per unique custom app event attributed to your ads. |
#| custom_app_event_rate | string | Custom event rate (app) (%) | The percentage of custom app events from all app installs attributed to your ads. |
#| custom_app_events | string | Custom events (app) | The number of custom app events attributed to your ads. |
#| cost_per_custom_app_event | string | Cost per custom event (app) | The average cost per custom app event attributed to your ads. |
#| value_per_custom_app_event | string | Value per custom event (app) | The average value per custom app event attributed to your ads. |
#| custom_app_events_value | string | Custom event value (app) | The total value of custom app events attributed to your ads. |
| Ad impression | | | <p><span style="color:darkred"><b>Note</b></span>: If you want to use Ad impression metrics, you can specify any of the following dimension groupings in the dimensions field of the request:<ul><li>one ID dimension ( `advertiser_id`, `campaign_id`, `adgroup_id`, or `ad_id`) </li><li>one ID dimension + `stat_time_day`</li></ul>|
#| unique_ad_impression_events | string | Unique ad impressions | The number of unique ad impression events from your mobile app counted as app events and attributed to your ads. |
#| cost_per_unique_ad_impression_event | string | Cost per unique ads impression | The average cost of each unique ad impression event attributed to your ad. |
#| customized_ad_impression_event_rate | string | Unique ad impression rate (%) | The percentage of unique ad impression events out of all app install events. |
#| ads_impression_events | string | Ads impressions | The total number of ad impression events from your mobile app counted as app events and attributed to your ads. |
#| cost_pre_ad_impression_event | string | Cost per ads impression | The average cost of each ad impression event attributed to your ad. |
#| value_per_ad_impression_event | string | Value per ads impression| The average value of each ad impression event attributed to your ad. |
#| total_ad_impression_events_value | string | Ads impression value | The total value returned from all ad impression events. |
#| total_ad_impression_roas | string | Ads impression ROAS | The total return on ad spend (ROAS) from ad impression events. |
#| ad_impression_ad_revenue_roas_day0 | string | Day 0 ad revenue ROAS | Total return on ad spend (ROAS) from ad revenue within 24 hours of app install. |
#| ad_impression_ad_revenue_roas_day2 | string | Day 2 ad revenue ROAS | Total return on ad spend (ROAS) from ad revenue within 72 hours of app install. |
#| ad_impression_ad_revenue_roas_day6 | string | Day 6 ad revenue ROAS | Total return on ad spend (ROAS) from ad revenue within 168 hours of app install. |
#| ad_impression_ad_revenue_day0 | string | Day 0 ad revenue | Total ad revenue within 24 hours of app install. |
#| ad_impression_ad_revenue_day2 | string | Day 2 ad revenue | Total ad revenue within 72 hours of app install. |
#| ad_impression_ad_revenue_day6 | string | Day 6 ad revenue | Total ad revenue within 168 hours of app install. |
```

### Website metrics
Website metrics measure actions taken on websites as a result of ads, such as completed purchases. 

```xtable
| Field {34%}| Type{8%}| Description{20%}| Detail{38%}|
|---|---|---|---|
| Purchase ROAS | | | |
#| complete_payment_roas | string | Purchase ROAS (website) | Return on ad spend (ROAS) from website purchase actions. |
| Purchase | | | |
#| complete_payment | string | Purchases (website) | Number of website purchase actions attributed to your ads. |
#| cost_per_complete_payment | string | Cost per purchase (website) | Average cost per website purchase action attributed to your ads. |
#| complete_payment_rate | string | Unique purchase rate (website) (%) | Percentage of website purchase actions from all clicks attributed to your ads. |
#| value_per_complete_payment | string | Value per purchase (website) | Average value per website purchase action attributed to your ads. |
#| total_complete_payment_rate | string | Purchase value (website) | Total value of website purchase actions attributed to your ads. |
| Landing page view | | | |
#| total_landing_page_view | string | Landing page views (website) | Number of landing page view events from your ads. |
#| cost_per_landing_page_view | string | Cost per landing page view (website) | Average cost per landing page view event on your website. |
#| landing_page_view_rate | string | Landing page view rate (website) | Percentage of click events that are landing page view events. |
| Page view | | | |
#| total_pageview | string | Page views (website) | Number of page view events. |
#| cost_per_pageview | string | Cost per page view (website) | Average cost per page view event. |
#| pageview_rate | string | Page view rate (website) (%) | Percentage of page view events out of all click events. |
#| avg_value_per_pageview | string | Value per page view (website) | Average value returned from each page view event. |
#| total_value_per_pageview | string | Total page view value (website) | Total value returned from all page view events. |
| Page View {-deprecated}   | | | |
#| page_browse_view | string | Page Browse | The number of page browse events. |
#| cost_per_page_browse_view | string | Cost per Page Browse | The average cost of each page browse event. |
#| page_browse_view_rate | string | Page Browse Rate (%) | The percentage of page browse events out of all click events. |
#| total_page_browse_view_value | string | Value per Page Browse | The average value returned from page browse events. |
#| value_per_page_browse_view | string | Total Page Browse Value | The total value returned from page browse events. |
| Click button | | | |
#| button_click | string | Button clicks (website) | The number of website click button actions attributed to your ads. |
#| cost_per_button_click | string | Cost per button click (website) | The average cost per website click button action attributed to your ads. |
#| button_click_rate | string | Unique button click rate (website) | The percentage of website click button actions from all clicks attributed to your ads. |
#| value_per_button_click | string | Value per button click (website) | The average value per website click button action attributed to your ads. |
#| total_button_click_value | string | Button click value (website) | The total value of website click button actions attributed to your ads. |
| Contact | | | |
#| online_consult | string | Contacts (website) | The number of website contact actions attributed to your ads. |
#| cost_per_online_consult | string | Cost per contact (website) | The average cost per website contact action attributed to your ads. |
#| online_consult_rate | string | Unique contact rate (website) | The percentage of website contact actions from all clicks attributed to your ads. |
#| value_per_online_consult | string | Value per contact (website) | The average value per website contact action attributed to your ads. |
#| total_online_consult_value | string | Contact value (website) | The total value of website contact actions attributed to your ads. |
| Registration | | | |
#| user_registration | string | Registrations (website) | The number of website complete registration actions attributed to your ads. |
#| cost_per_user_registration | string | Cost per registration (website) | The average cost per website complete registration action attributed to your ads. |
#| user_registration_rate | string | Unique registration rate (website) (%) | The percentage of website complete registration actions from all clicks attributed to your ads. |
#| value_per_user_registration | string | Value per registration (website) | The average value per website complete registration action attributed to your ads. |
#| total_user_registration_value | string | Registration value (website) | The total value of website complete registration actions attributed to your ads. |
| View content | | | |
#| page_content_view_events | string | Content views (website) | The number of website view content actions attributed to your ads. |
#| cost_per_page_content_view_event | string | Cost per content view (website) | The average cost per website view content action attributed to your ads. |
#| page_content_view_event_rate | string | Unique content view rate (website) (%) | The percentage of website view content actions from all clicks attributed to your ads. |
#| value_per_page_content_view_event | string | Value per content view (website) | The average value per website view content action attributed to your ads. |
#| total_page_view_content_events_value | string | Content view value (website) | The total value of website view content actions attributed to your ads. |
| Product Details Page Browse {-deprecated}   | | | |
#| product_details_page_browse | string | Product Details Page Browse | The number of product details page browse events. |
#| cost_per_product_details_page_browse | string | Product Details Page Browse Cost | The average cost of each product details page browse event. |
#| product_details_page_browse_rate | string | Product Details Page Browse Rate (%) | The percentage of product details page browse events out of all click events. |
#| value_per_product_details_page_browse | string | Value per Product Details Page Browse | The average value returned from product details page browse events. |
#| total_product_details_page_browse_value | string | Total Product Details Page Browse Value | The total value returned from product details page browse events. |
| Add to cart | | | |
#| web_event_add_to_cart | string | Adds to cart (website) | The number of website add to cart actions attributed to your ads. |
#| cost_per_web_event_add_to_cart | string | Cost per add to cart (website) | The average cost per website add to cart action attributed to your ads. |
#| web_event_add_to_cart_rate | string | Unique add to cart rate (website) (%) | The percentage of website add to cart actions from all clicks attributed to your ads. |
#| value_per_web_event_add_to_cart | string | Value per add to cart (website) | The average value per website add to cart action attributed to your ads. |
#| total_web_event_add_to_cart_value | string | Add to cart value (website) | The total value of website add to cart actions attributed to your ads. |
| Place order | | | |
#| on_web_order | string | Orders placed (website) | The number of website place order actions attributed to your ads. |
#| cost_per_on_web_order | string | Cost per order placed (website) | The average cost per website place order action attributed to your ads. |
#| on_web_order_rate | string | Unique orders placed rate (website) (%) | The percentage of website place order actions from all clicks attributed to your ads. |
#| value_per_on_web_order | string | Value per order placed (website) | The average value per website place order action attributed to your ads. |
#| total_on_web_order_value | string | Orders placed value (website) | The total value of website place order actions attributed to your ads. |
| Initiate checkout | | | |
#| initiate_checkout | string | Checkouts initiated (website) | The number of website initiate checkout actions attributed to your ads. |
#| cost_per_initiate_checkout | string | Cost per checkout initiated (website) | The average cost per website initiate checkout action attributed to your ads. |
#| initiate_checkout_rate | string | Unique checkout initiation rate (website) (%) | The percentage of website initiate checkout actions from all clicks attributed to your ads. |
#| value_per_initiate_checkout | string | Value per checkout initiated (website) | The average value per website initiate checkout action attributed to your ads. |
#| total_initiate_checkout_value | string | Checkout initiation value (website) | The total value of website initiate checkout actions attributed to your ads. |
| Add payment info | | | |
#| add_billing | string | Payment info added (website) | Number of add payment info actions on your website. |
#| cost_per_add_billing | string | Cost per payment info added (website) | Average cost per add payment info action on your website attributed to your ads. |
#| add_billing_rate | string | Unique payment info added rate (%) (website) | Percentage of add payment info actions on your website from all clicks attributed to your ads. |
#| value_per_add_billing | string | Value per payment info added (website) | Average value per add payment info action on your website attributed to your ads. |
#| total_add_billing_value | string | Add payment info value (website) | Total value of add payment info actions on your website attributed to your ads. |
| Search | | | |
#| page_event_search | string | Searches (website) | The number of website search actions attributed to your ads. |
#| cost_per_page_event_search | string | Cost per search (website) | The average cost per website search action attributed to your ads. |
#| page_event_search_rate | string | Unique search rate (website) (%) | The percentage of website search actions from all clicks attributed to your ads. |
#| value_per_page_event_search | string | Value per search (website) | The average value per website search action attributed to your ads. |
#| total_page_event_search_value | string | Search value (website) | The total value of website search actions attributed to your ads. |
| Lead | | | |
#| form | string | Form submissions (website) | The number of website lead actions attributed to your ads. |
#| cost_per_form | string | Cost per form submitted (website) | The average cost per website lead action attributed to your ads. |
#| form_rate | string | Unique form submission rate (website) (%) | The percentage of website lead actions from all clicks attributed to your ads. |
#| value_per_form | string | Value per form submitted (website) | The average value per website lead attributed to your ads. |
#| total_form_value | string | Form submission value (website) | The total value of website lead actions attributed to your ads. |
| Download | | | |
#| download_start | string | Downloads (website) | The number of website download actions attributed to your ads. |
#| cost_per_download_start | string | Cost per download (website) | The average cost per website download action attributed to your ads. |
#| download_start_rate | string | Unique download rate (website) (%) | The percentage of website download actions from all clicks attributed to your ads. |
#| value_per_download_start | string | Value per download (website) | The average value per website download action attributed to your ads. |
#| total_download_start_value | string | Download value (website) | The total value of website download actions attributed to your ads. |
| Add to wishlist | | | |
#| on_web_add_to_wishlist | string | Adds to wishlist (website) | The number of website add to wishlist actions attributed to your ads. |
#| cost_per_on_web_add_to_wishlist | string | Cost per add to wishlist (website) | The average cost per website add to wishlist action attributed to your ads. |
#| on_web_add_to_wishlist_per_click | string | Unique add to wishlist rate (website) (%) | The percentage of website add to wishlist actions from all clicks attributed to your ads. |
#| value_per_on_web_add_to_wishlist | string | Value per add to wishlist (website) | The average value per website add to wishlist action attributed to your ads. |
#| total_on_web_add_to_wishlist_value | string | Add to wishlist value (website) | The total value of website add to wishlist actions attributed to your ads. |
| Subscribe | | | |
#| on_web_subscribe | string | Subscriptions (website) | The number of website subscribe actions attributed to your ads. |
#| cost_per_on_web_subscribe | string | Cost per subscription (website) | The average cost per website subscribe action attributed to your ads. |
#| on_web_subscribe_per_click | string | Unique subscription rate (website) (%) | The percentage of website subscribe actions from all clicks attributed to your ads. |
#| value_per_on_web_subscribe | string | Value per subscription (website) | The average value per website subscribe action attributed to your ads. |
#| total_on_web_subscribe_value | string | Subscription value (website) | The total value of website subscribe actions attributed to your ads. |
| Find location | | | |
#| website_total_find_location | string | Total find location | The number of find location events. |
#| website_cost_per_find_location | string | Cost per find location | The average cost of each find location event. |
#| website_find_location_rate | string | Find location rate | The percentage of find location events out of all click events. |
#| website_value_per_find_location | string | Value per find location | The average value returned from each find location event. |
#| website_total_find_location_value | string | Total find location value | The total value returned from all find location events. |
| Schedule | | | |
#| website_total_schedule | string | Total schedule | The number of schedule events. |
#| website_cost_per_schedule | string | Cost per schedule | The average cost of each schedule event. |
#| website_schedule_rate | string | Schedule rate | The percentage of schedule events out of all click events. |
#| website_value_per_schedule | string | Value per schedule | The average value returned from each schedule event. |
#| website_total_schedule_value | string | Total schedule value | The total value returned from all schedule events. |
| Customize product | | | |
#| website_total_customize_product | string | Total customize product | The number of customize product events. |
#| website_cost_per_customize_product | string | Cost per customize product | The average cost of each customize product event. |
#| website_customize_product_rate | string | Customize product rate | The percentage of customize product events out of all click events. |
#| website_value_per_customize_product | string | Value per customize product | The average value returned from each customize product event. |
#| website_total_customize_product_value | string | Total customize product value | The total value returned from all customize product events. |
| Custom event | | | |
#| custom_page_events | string | Custom events (website) | The number of custom web events attributed to your ads. |
#| cost_per_custom_page_event | string | Cost per custom event (website) | The average cost per custom web event attributed to your ads. |
#| custom_page_event_rate | string | Custom event rate (website) (%) | The percentage of custom web events from all clicks attributed to your ads. |
#| value_per_custom_page_event | string | Value per custom event (website) | The average value per custom web event attributed to your ads. |
#| custom_page_events_value | string | Custom event value (website) | The total value of custom web events attributed to your ads. |
```

### TikTok metrics
TikTok metrics measure conversions directly within TikTok, including purchase actions and checkouts initiated.

#### Paid metrics
> <span style="color:DodgerBlue">**Note**</span><br>
> TikTok paid metrics are supported for any of the following dimension groupings:
> - <strong>one</strong> ID dimension (`advertiser_id`/`campaign_id`/`adgroup_id`/`ad_id_v2`/`ad_id`)
> - <strong>one</strong> ID dimension (`advertiser_id`/`campaign_id`/`adgroup_id`/`ad_id_v2`/`ad_id`) and the time dimension `stat_time_day`.

```xtable
| Field {39%}| Type{6%}| Description{20%}| Detail{35%}|
|---|---|---|---|
| Purchases ROAS (TikTok) | | | |
#| onsite_purchases_roas | string | Purchases ROAS (TikTok) | The return on ad spend (ROAS) from TikTok purchase actions. |
| Purchases (TikTok) | | | |
#| onsite_total_purchase | string | Purchases (TikTok) | The number of TikTok purchase actions attributed to your ads. |
#| onsite_cost_per_purchase | string | Cost per purchase (TikTok) | The average cost per TikTok purchase action attributed to your ads. |
#| onsite_purchase_rate | string | Purchase rate (TikTok) (%) | The percentage of TikTok purchase actions from all clicks attributed to your ads. |
#| onsite_value_per_purchase | string | Value per purchase (TikTok) | The average value per TikTok purchase action attributed to your ads. |
#| onsite_total_purchase_value | string | Purchase value (TikTok) | The total value of TikTok purchase actions attributed to your ads. |
#|onsite_unique_purchase | string | Unique purchase | Number of unique purchase actions attributed to your ad. |
#|onsite_cost_per_unique_purchase | string | Cost per unique purchase | Average cost per unique purchase action attributed to your ad. |
#|onsite_total_purchase_value_calendar_day0 | string | Calendar day 0 purchase value | Total value of all purchase actions from the time of click until the end of that day. |
#|onsite_total_purchase_value_calendar_day6 | string | Calendar day 6 purchase value | Total value of all purchase actions from the time of click until the end of the 6th day that follows. |
#|onsite_total_purchase_value_calendar_day13 | string | Calendar day 13 purchase value | Total value of all purchase actions from the time of click until the end of the 13th day that follows. |
#|onsite_total_purchase_roas_calendar_day0 | string | Calendar Day 0 purchase ROAS | Total return on ad spend (ROAS) from purchase actions from the time of click until the end of that day. |
#|onsite_total_purchase_roas_calendar_day6 | string | Calendar day 6 purchase ROAS | Total return on ad spend (ROAS) from purchase actions from the time of click until the end of the 6th day that follows. |
#|onsite_total_purchase_roas_calendar_day13 | string | Calendar day 13 purchase ROAS | Total return on ad spend (ROAS) from purchase actions from the time of click until the end of the 13th day that follows. |
#|onsite_total_purchase_value_day0 | string | Day 0 purchase value | Total value of all purchase actions within 24 hours of click. |
#| onsite_total_purchase_value_day1 | string | Day 1 purchase value | The total value of all purchase events that occur within 48 hours of a click. |
#| onsite_total_purchase_value_day2 | string | Day 2 purchase value | The total value of all purchase events that occur within 72 hours of a click. |
#| onsite_total_purchase_value_day3 | string | Day 3 purchase value | The total value of all purchase events that occur within 96 hours of a click. |
#| onsite_total_purchase_value_day4 | string | Day 4 purchase value | The total value of all purchase events that occur within 120 hours of a click. |
#| onsite_total_purchase_value_day5 | string | Day 5 purchase value | The total value of all purchase events that occur within 144 hours of a click. |
#|onsite_total_purchase_value_day6 | string | Day 6 purchase value | Total value of all purchase actions within 168 hours of click. |
#|onsite_total_purchase_value_day13 | string | Day 13 purchase value | Total value of all purchase actions within 336 hours of click. |
#| onsite_total_purchase_value_day20 | string | Day 20 purchase value | The total value of all purchase events that occur within 504 hours of a click. |
#| onsite_total_purchase_value_day27 | string | Day 27 purchase value | The total value of all purchase events that occur within 672 hours of a click. |
#| onsite_total_purchase_value_day29 | string | Day 29 purchase value | The total value of all purchase events that occur within 720 hours of a click. |
#|onsite_total_purchase_roas_day0 | string | Day 0 purchase ROAS | Total return on Mini spend (ROAS) from purchase actions within 24 hours of click. |
#| onsite_total_purchase_roas_day1 | string | Day 1 purchase ROAS | The return on ad spend (ROAS) from TikTok purchase events that occur within 48 hours of a click. |
#| onsite_total_purchase_roas_day2 | string | Day 2 purchase ROAS | The return on ad spend (ROAS) from TikTok purchase events that occur within 72 hours of a click. |
#| onsite_total_purchase_roas_day3 | string | Day 3 purchase ROAS | The return on ad spend (ROAS) from TikTok purchase events that occur within 96 hours of a click. |
#| onsite_total_purchase_roas_day4 | string | Day 4 purchase ROAS | The return on ad spend (ROAS) from TikTok purchase events that occur within 120 hours of a click. |
#| onsite_total_purchase_roas_day5 | string | Day 5 purchase ROAS | The return on ad spend (ROAS) from TikTok purchase events that occur within 144 hours of a click. |
#|onsite_total_purchase_roas_day6 | string | Day 6 purchase ROAS | Total return on Mini spend (ROAS) from purchase actions within 168 hours of click. |
#|onsite_total_purchase_roas_day13 | string | Day 13 purchase ROAS | Total return on ad spend (ROAS) from purchase actions within 336 hours of click. |
#| onsite_total_purchase_roas_day20 | string | Day 20 purchase ROAS | The return on ad spend (ROAS) from TikTok purchase events that occur within 504 hours of a click. |
#| onsite_total_purchase_roas_day27 | string | Day 27 purchase ROAS | The return on ad spend (ROAS) from TikTok purchase events that occur within 672 hours of a click. |
#| onsite_total_purchase_roas_day29 | string | Day 29 purchase ROAS | The return on ad spend (ROAS) from TikTok purchase events that occur within 720 hours of a click. |
| Checkouts initiated (TikTok)  | | | |
#| onsite_total_checkout_initiation | string | Checkouts initiated (TikTok) | The number of TikTok checkouts initiated actions attributed to your ads. |
#| onsite_cost_per_checkout_initiation | string | Cost per checkout initiation (TikTok) | The average cost per TikTok checkout initiation action attributed to your ads. |
#| onsite_checkout_initiation_rate | string | Checkout initiation rate (TikTok) (%) | The percentage of TikTok checkout initiation actions from all clicks attributed to your ads. |
#| onsite_value_per_checkout_initiation | string | Value per checkout initiation (TikTok) | The average value per TikTok checkout initiation action attributed to your ads. |
#| onsite_total_checkout_initiation_value | string | Checkout initiation value (TikTok) | The total value of TikTok checkout initiation actions attributed to your ads. |
#|onsite_unique_checkout_initiation | string | Unique checkout | Number of unique checkout events attributed to your ad. |
#|onsite_cost_per_unique_checkout_initiation | string | Cost per unique checkout | Average cost per unique checkout action attributed to your ad. |
| Add to cart (TikTok) | | | |
#| onsite_total_add_to_cart | string | Add to cart (TikTok) | The number of TikTok add to cart actions attributed to your ads. |
#| onsite_cost_per_add_to_cart | string | Cost per add to cart (TikTok) | The average cost per TikTok add to cart action attributed to your ads. |
#| onsite_add_to_cart_rate | string | Add to cart rate (TikTok) (%) | The percentage of TikTok add to cart actions from all clicks attributed to your ads. |
#| onsite_value_per_add_to_cart | string | Value per add to cart (TikTok) | The average value per TikTok add to cart action attributed to your ads. |
#| onsite_total_add_to_cart_value | string | Add to cart value (TikTok) | The total value of TikTok add to cart actions attributed to your ads. |
#|onsite_unique_add_to_cart | string | Unique add to cart events | Number of unique add to cart events attributed to your ad. |
#|onsite_cost_per_unique_add_to_cart | string | Cost per unique add to cart action | Average cost per unique add to cart action attributed to your ad. |
| Product details page view| | | |
#| onsite_total_product_details_page_view | string | Product details page view (TikTok) | The number of TikTok product details page view actions attributed to your ads. |
#| onsite_cost_per_product_details_page_view | string | Cost per product details page view (TikTok) | The average cost per TikTok product details page view action attributed to your ads. |
#| onsite_product_details_page_view_rate | string | Product details page view rate (TikTok) (%) | The percentage of TikTok product details page view actions from all clicks attributed to your ads. |
#| onsite_value_per_product_details_page_view | string | Value per product details page view (TikTok) | The average value per TikTok product details page view action attributed to your ads. |
#| onsite_total_product_details_page_view_value | string | Product details page view value (TikTok) | The total value of TikTok product details page view actions attributed to your ads. |
| Active by conversion time | | | |
#|onsite_unique_first_launch_conversion_time | string | Active by conversion time | First launches attributed to your ad. |
#|onsite_cost_per_unique_first_launch_conversion_time | string | Cost per active by conversion time | Average cost per launch. |
| Active | | | |
#|onsite_unique_first_launch | string | Active by impression time | First launches attributed to your ad. |
#|onsite_cost_per_unique_first_launch | string | Cost per active by impression time | Average cost per first launch. |
| Launch | | | |
#|onsite_unique_non_first_launch | string | Unique launch | Number of unique non-first launches attributed to your ad. |
#|onsite_cost_per_unique_non_first_launch | string | Cost per unique launch | Average cost for each unique non-first launch that is attributed to your ad. |
#|onsite_launch_rate | string | Launch rate (%) | Percentage of non-first launch actions from all clicks attributed to your ad. |
#|onsite_total_non_first_launch | string | Total launch | Non-first launch actions attributed to your ad. |
#|onsite_cost_per_non_first_launch | string | Cost per launch | Average cost for each non-first launch attributed to your ad. |
| Registration | | | |
#|onsite_unique_registration | string | Unique registration | Number of unique registrations attributed to your ad. |
#|onsite_cost_per_unique_registration | string | Cost per unique registration | Average cost for each unique registration attributed to your ad. |
#|onsite_registration_rate | string | Registration rate (%) | Percentage of registrations from all clicks attributed to your ad. |
#|onsite_total_registration | string | Total registration | Number of registrations attributed to your ad. |
#|onsite_cost_per_registration | string | Cost per registration | Average cost for each registration attributed to your ad. |
| Ad impressions | | | |
#|onsite_unique_ad_impression | string | Unique ad impression event | Number of unique ad impression events attributed to your ad. |
#|onsite_cost_per_unique_ad_impression | string | Cost per unique ad impression event | Average cost for each unique ad impression event attributed to your ad. |
#|onsite_ad_impression_rate | string | Ad impression event rate | Percentage of ad impression events from all clicks attributed to your ad. |
#|onsite_total_ad_impression | string | Total ad impression events | Number of ad impression events attributed to your ad. |
#|onsite_cost_per_ad_impression | string | Cost per ad impression event | Average cost for each ad impression event attributed to your ad. |
#|onsite_total_ad_impression_value | string | Total ad impression value | Total value for each ad impression event attributed to your ad. |
#|onsite_value_per_ad_impression | string | Value per ad impression event | Value for each ad impression event attributed to your ad. |
#|onsite_ad_impression_ad_revenue_calendar_day0 | string | Calendar day 0 ad revenue | Total ad revenue collected from time of click until end of that day. |
#|onsite_ad_impression_ad_revenue_calendar_day6 | string | Calendar day 6 ad revenue | Total ad revenue collected from the time of click until the end of the 6th day that follows. |
#|onsite_ad_impression_ad_revenue_calendar_day13 | string | Calendar day 13 ad revenue | Total ad revenue collected from the time of click until the end of the 13th day that follows. |
#|onsite_ad_impression_ad_revenue_roas_calendar_day0 | string | Calendar Day 0 ad revenue ROAS | Total return on ad spend (ROAS) from ad revenue from the time of click until the end of that day. |
#|onsite_ad_impression_ad_revenue_roas_calendar_day6 | string | Calendar Day 6 ad revenue ROAS | Total return on ad spend (ROAS) from ad revenue from the time of click until the end of the 6th day that follows. |
#|onsite_ad_impression_ad_revenue_roas_calendar_day13 | string | Calendar Day 13 ad revenue ROAS | Total return on ad spend (ROAS) from ad revenue from the time of click until the end of the 13th day that follows. |
#|onsite_ad_impression_ad_revenue_day0 | string | Day 0 ad revenue | Total ad revenue within 24 hours of click. |
#| onsite_ad_impression_ad_revenue_day1 | string | Day 1 ad revenue | Revenue generated within 48 hours of a click. |
#| onsite_ad_impression_ad_revenue_day2 | string | Day 2 ad revenue | Revenue generated within 72 hours of a click. |
#| onsite_ad_impression_ad_revenue_day3 | string | Day 3 ad revenue | Revenue generated within 96 hours of a click. |
#| onsite_ad_impression_ad_revenue_day4 | string | Day 4 ad revenue | Revenue generated within 120 hours of a click. |
#| onsite_ad_impression_ad_revenue_day5 | string | Day 5 ad revenue | Revenue generated within 144 hours of a click. |
#|onsite_ad_impression_ad_revenue_day6 | string | Day 6 ad revenue | Total ad revenue within 168 hours of click. |
#|onsite_ad_impression_ad_revenue_day13 | string | Day 13 ad revenue | Total ad revenue within 336 hours of click. |
#|onsite_ad_impression_ad_revenue_roas_day0 | string | Day 0 ad revenue ROAS | Total return on ad spend (ROAS) from ad revenue within 24 hours of click. |
#| onsite_ad_impression_ad_revenue_roas_day1 | string | Day 1 ad revenue ROAS | The return on ad spend (ROAS) from TikTok ad revenue within 48 hours of a click. |
#| onsite_ad_impression_ad_revenue_roas_day2 | string | Day 2 ad revenue ROAS | The return on ad spend (ROAS) from TikTok purchase and subscription events that occur within 72 hours of a click. |
#| onsite_ad_impression_ad_revenue_roas_day3 | string | Day 3 ad revenue ROAS | The return on ad spend (ROAS) from TikTok purchase and subscription events that occur within 96 hours of a click. |
#| onsite_ad_impression_ad_revenue_roas_day4 | string | Day 4 ad revenue ROAS | The return on ad spend (ROAS) from TikTok purchase and subscription events that occur within 120 hours of a click. |
#| onsite_ad_impression_ad_revenue_roas_day5 | string | Day 5 ad revenue ROAS | The return on ad spend (ROAS) from TikTok purchase and subscription events that occur within 144 hours of a click. |
#|onsite_ad_impression_ad_revenue_roas_day6 | string | Day 6 ad revenue ROAS | Total return on ad spend (ROAS) from ad revenue within 168 hours of click. |
#|onsite_ad_impression_ad_revenue_roas_day13 | string | Day 13 ad revenue ROAS | Total return on ad spend (ROAS) from ad revenue within 336 hours of click. |
| Add to wishlist | | | |
#| onsite_add_to_wishlist | string | Adds to wishlist (TikTok) | The number of add to wishlist actions attributed to your ads. |
#| cost_per_onsite_add_to_wishlist | string | Cost per add to wishlist (TikTok) | The average cost per add to wishlist action attributed to your ads. |
#| onsite_add_to_wishlist_rate | string | Unique add to wishlist rate (TikTok) | The percentage of add to wishlist actions from all clicks attributed to your ads. |
#| value_per_onsite_add_to_wishlist | string | Value per add to wishlist (TikTok) | The average value per add to wishlist action attributed to your ads. |
#| total_onsite_add_to_wishlist_value | string | Add to wishlist value (TikTok) | The total value of add to wishlist actions attributed to your ads. |
| Add billing | | | |
#| onsite_add_billing | string | Billing adds (TikTok) | Number of add billing events attributed to your ads within a TikTok-owned property. |
#| cost_per_onsite_add_billing | string | Cost per billing add (TikTok) | Average cost per add billing event within a TikTok-owned property. |
#| onsite_add_billing_rate | string | Billing add rate (TikTok) (%) | Percentage of add billing events out of all click events within a TikTok-owned property. |
#| value_per_onsite_add_billing | string | Value per billing add (TikTok) | Average value returned from each add billing event within a TikTok-owned property. |
#| total_onsite_add_billing_value | string | Billing add value (TikTok) | Total value returned from all add billing events within a TikTok-owned property. |
| Lead | | | |
#| onsite_form | string | Form submissions (TikTok) | The number of lead actions attributed to your ads. |
#| cost_per_onsite_form | string | Cost per form submitted (TikTok) | The average cost per lead action attributed to your ads. |
#| onsite_form_rate | string | Unique form submission rate (TikTok) | The percentage of lead actions from all clicks attributed to your ads. |
#| value_per_onsite_form | string | Value per form submitted (TikTok) | The average value per lead attributed to your ads. |
#| total_onsite_form_value | string | Form submission value (TikTok) | The total value of lead actions attributed to your ads. |
| Filtered out form submissions | | | |
#| onsite_total_filtered_out_form_submission | string | Filtered out form submissions (TikTok) | This is the number of users that were disqualified and not counted as submissions due to the logic you set. |
| App store click | | | |
#| onsite_download_start | string | App store clicks (TikTok) | Number of app store click events attributed to your ads within a TikTok-owned property. For the ads placed on Pangle, this metric may be incomplete due to the automatic traffic optimization strategy. |
#| cost_per_onsite_download_start | string | Cost per app store click (TikTok) | Average cost per app store click event within a TikTok-owned property. For the ads placed on Pangle, this metric may be incomplete due to the automatic traffic optimization strategy. |
#| onsite_download_start_rate | string | App store click rate (TikTok) (%) | Percentage of app store click events out of all click events within a TikTok-owned property. For the ads placed on Pangle, this metric may be incomplete due to the automatic traffic optimization strategy. |
| Destination visit| | |<br><p><span style="color:darkred"><b>Note</b></span>: <ul><li> Destination visit (TikTok) metrics can only be used in synchronous basic reports. </li><li> Destination visit (TikTok) metrics are supported for the following dimension groupings: <ul><li><strong>one</strong> ID dimension (`advertiser_id`, `campaign_id`, `adgroup_id`, or `ad_id`). </li><li><strong>one</strong> ID dimension (`advertiser_id`, `campaign_id`, `adgroup_id`, or `ad_id`) and `stat_time_day`. </li></ul></li></ul>   |
#| onsite_destination_visits | string | Destination visits (TikTok) | The number of destination visit events that are attributed to your ads within a TikTok-owned property. |
#| cost_per_onsite_destination_visit | string | Cost per destination visit (TikTok) | The average cost of each destination visit event within a TikTok-owned property. |
#| onsite_destination_visit_rate | string | Destination visit rate (TikTok) (%) | The percentage of destination visit events out of all click events within a TikTok-owned property. |
| Page view | | | |
#| ix_page_view_count | string | Page views (TikTok) | Number of page views on the instant page. For the ads placed on Pangle, this metric may be incomplete due to the automatic traffic optimization strategy. |
#| cost_per_ix_page_view_count | string | Cost per page view (TikTok) | Average cost per page view event within a TikTok-owned property. For the ads placed on Pangle, this metric may be incomplete due to the automatic traffic optimization strategy. |
#| ix_page_view_count_rate | string | Page view rate (TikTok) (%) | Percentage of page view events out of all click events within a TikTok-owned property. For the ads placed on Pangle, this metric may be incomplete due to the automatic traffic optimization strategy. |
| Outbound clicks | | | |
#| ix_button_click_count | string | Outbound clicks (TikTok) | Number of call-to-action button click events within a TikTok-owned property. For the ads placed on Pangle, this metric may be incomplete due to the automatic traffic optimization strategy. |
#| cost_per_ix_button_click_count | string | Cost per outbound click (TikTok) | Average cost per call-to-action button click event within a TikTok-owned property. For the ads placed on Pangle, this metric may be incomplete due to the automatic traffic optimization strategy. |
#| ix_button_click_count_rate | string | Outbound click rate (TikTok) (%) | Percentage of call-to-action button click events out of all click events within a TikTok-owned property. For the ads placed on Pangle, this metric may be incomplete due to the automatic traffic optimization strategy. |
| Product clicks | | | |
#| ix_product_click_count | string | Product clicks (TikTok) | Number of product clicks on the instant page that leads to detail page views. |
#| cost_per_ix_product_click_count | string | Cost per product clicks (TikTok) | Average cost per product click event within a TikTok-owned property. |
#| ix_product_click_count_rate | string | Product clicks rate (TikTok) (%) | Percentage of product click events out of all click events within a TikTok-owned property. |
| Subscriptions (TikTok) | | | |
#| onsite_unique_subscribe | string | Unique subscriptions (TikTok) | The number of unique subscribe events on TikTok, attributed to your ads. |
#| onsite_cost_per_unique_subscribe | string | Cost per unique subscription (TikTok) | The average cost of each unique subscribe event, attributed to your ads. |
#| onsite_subscribe_rate | string | Subscription rate (TikTok) (%) | The percentage of subscribe events on TikTok attributed to your ads out of the number of clicks your ads received. |
#| onsite_total_subscribe | string | Subscriptions (TikTok) | The number of subscribe events on TikTok attributed to your ads. |
#| onsite_cost_per_total_subscribe | string | Cost per subscription (TikTok) | The average cost per subscribe event on TikTok attributed to your ads. |
#| onsite_value_per_subscribe | string | Value per subscription (TikTok) | The average value per subscribe event on TikTok attributed to your ads. |
#| onsite_total_subscribe_value | string | Subscription value (TikTok) | The total value of subscribe events on TikTok attributed to your ads. |
#| onsite_subscribe_value_day0 | string | Day 0 subscription value | The total value of all subscribe events that occur within 24 hours of a click. |
#| onsite_subscribe_value_day1 | string | Day 1 subscription value | The total value of all subscribe events that occur within 48 hours of a click. |
#| onsite_subscribe_value_day2 | string | Day 2 subscription value | The total value of all subscribe events that occur within 72 hours of a click. |
#| onsite_subscribe_value_day3 | string | Day 3 subscription value | The total value of all subscribe events that occur within 96 hours of a click. |
#| onsite_subscribe_value_day4 | string | Day 4 subscription value | The total value of all subscribe events that occur within 120 hours of a click. |
#| onsite_subscribe_value_day5 | string | Day 5 subscription value | The total value of all subscribe events that occur within 144 hours of a click. |
#| onsite_subscribe_value_day6 | string | Day 6 subscription value | The total value of all subscribe events that occur within 168 hours of a click. |
#| onsite_subscribe_value_day13 | string | Day 13 subscription value | The total value of all subscribe events that occur within 366 hours of a click. |
#| onsite_subscribe_value_day20 | string | Day 20 subscription value | The total value of all subscribe events that occur within 504 hours of a click. |
#| onsite_subscribe_value_day27 | string | Day 27 subscription value | The total value of all subscribe events that occur within 672 hours of a click. |
#| onsite_subscribe_value_day29 | string | Day 29 subscription value | The total value of all subscribe events that occur within 720 hours of a click. |
| Ad revenue ROAS (TikTok) | | | |
#| onsite_ad_impression_ad_revenue_roas | string | Ad revenue ROAS (TikTok) | The return on ad spend (ROAS) from ad revenue. |
```

#### Native Growth metrics

> <span style="color:DodgerBlue">**Note**</span><br>
> - You can only use TikTok Native Growth metrics in synchronous basic reports through [/report/integrated/get/](https://business-api.tiktok.com/portal/docs/run-a-synchronous-report/v1.3).
> - TikTok Native Growth metrics are supported for any of the following dimension groupings:
>   - `minis_id` only
>   - `minis_id` + **one** ID dimension (`advertiser_id`/`campaign_id`/`adgroup_id`/`ad_id_v2`/`ad_id`)
>   - `minis_id` + **one** ID dimension (`advertiser_id`/`campaign_id`/`adgroup_id`/`ad_id_v2`/`ad_id`) + `stat_time_day`
>   - `minis_id` + `stat_time_day`
>   - **one** ID dimension (`advertiser_id`/`campaign_id`/`adgroup_id`/`ad_id_v2`/`ad_id`) only
>   - **one** ID dimension (`advertiser_id`/`campaign_id`/`adgroup_id`/`ad_id_v2`/`ad_id`) + `stat_time_day`

```xtable
| Field{39%} | Type{8%} | Description{24%} | Detail{29%} |
|---|---|---|---|
| Purchases (TikTok) | | | |
#| native_growth_purchase_roas | string | Native Growth purchase ROAS (TikTok) | The total return on ad spend (ROAS) from all TikTok purchase actions. |
#| native_growth_total_purchase_event_count | string | Native Growth total purchase (TikTok) | The number of all TikTok purchase actions. |
#| native_growth_unique_purchase | string | Native Growth unique purchase (TikTok) | Number of all unique purchase actions. |
#| native_growth_cost_per_unique_purchase | string | Native Growth cost per unique purchase (TikTok) | Average cost per Native Growth unique purchase action. |
#| native_growth_cost_per_purchase | string | Native Growth cost per purchase (TikTok) | The average cost per Native Growth TikTok purchase action. |
#| native_growth_purchase_rate | string | Native Growth purchase rate (TikTok) | The percentage of Native Growth TikTok purchase actions from all clicks attributed to your ads. |
#| native_growth_value_per_purchase | string | Native Growth value per purchase (TikTok) | The average value per Native Growth TikTok purchase action |
#| native_growth_total_purchase_value | string | Native Growth total purchase value (TikTok) | The total value of Native Growth TikTok purchase actions. |
#| native_growth_purchase_event_count_d0 | string | Native Growth day 0 purchase | The number of Native Growth TikTok purchase events that occur within 24 hours of a click. |
#| native_growth_purchase_value_d0 | string | Native Growth day 0 purchase value | The total value of all purchase events that occur within 24 hours of a click. |
#| native_growth_purchase_value_d1 | string | Native Growth day 1 purchase value | The total value of all purchase events that occur within 48 hours of a click. |
#| native_growth_purchase_value_d2 | string | Native Growth day 2 purchase value | The total value of all purchase events that occur within 72 hours of a click. |
#| native_growth_purchase_value_d3 | string | Native Growth day 3 purchase value | The total value of all purchase events that occur within 96 hours of a click. |
#| native_growth_purchase_value_d4 | string | Native Growth day 4 purchase value | The total value of all purchase events that occur within 120 hours of a click. |
#| native_growth_purchase_value_d5 | string | Native Growth day 5 purchase value | The total value of all purchase events that occur within 144 hours of a click. |
#| native_growth_purchase_value_d6 | string | Native Growth day 6 purchase value | The total value of all purchase events that occur within 168 hours of a click. |
#| native_growth_purchase_value_d13 | string | Native Growth day 13 purchase value | The total value of all purchase events that occur within 336 hours of a click. |
#| native_growth_purchase_value_d20 | string | Native Growth day 20 purchase value | The total value of all purchase events that occur within 504 hours of a click. |
#| native_growth_purchase_value_d27 | string | Native Growth day 27 purchase value | The total value of all purchase events that occur within 672 hours of a click. |
#| native_growth_purchase_value_d29 | string | Native Growth day 29 purchase value | The total value of all purchase events that occur within 720 hours of a click. |
#| native_growth_purchase_value_d31 | string | Native Growth day 31 purchase value | The total value of all purchase events that occur within 768 hours of a click. |
#| native_growth_purchase_roas_d0 | string | Native Growth day 0 purchase ROAS | The return on ad spend (ROAS) from Native Growth TikTok purchase events that occur within 24 hours of a click. |
#| native_growth_purchase_roas_d1 | string | Native Growth day 1 purchase ROAS | The return on ad spend (ROAS) from Native Growth TikTok purchase events that occur within 48 hours of a click. |
#| native_growth_purchase_roas_d2 | string | Native Growth day 2 purchase ROAS | The return on ad spend (ROAS) from Native Growth TikTok purchase events that occur within 72 hours of a click. |
#| native_growth_purchase_roas_d3 | string | Native Growth day 3 purchase ROAS | The return on ad spend (ROAS) from Native Growth TikTok purchase events that occur within 96 hours of a click. |
#| native_growth_purchase_roas_d4 | string | Native Growth day 4 purchase ROAS | The return on ad spend (ROAS) from Native Growth TikTok purchase events that occur within 120 hours of a click. |
#| native_growth_purchase_roas_d5 | string | Native Growth day 5 purchase ROAS | The return on ad spend (ROAS) from Native Growth TikTok purchase events that occur within 144 hours of a click. |
#| native_growth_purchase_roas_d6 | string | Native Growth day 6 purchase ROAS | The return on ad spend (ROAS) from Native Growth TikTok purchase events that occur within 168 hours of a click. |
#| native_growth_purchase_roas_d13 | string | Native Growth day 13 purchase ROAS | The return on ad spend (ROAS) from Native Growth TikTok purchase events that occur within 336 hours of a click. |
#| native_growth_purchase_roas_d20 | string | Native Growth day 20 purchase ROAS | The return on ad spend (ROAS) from Native Growth TikTok purchase events that occur within 504 hours of a click. |
#| native_growth_purchase_roas_d27 | string | Native Growth day 27 purchase ROAS | The return on ad spend (ROAS) from Native Growth TikTok purchase events that occur within 672 hours of a click. |
#| native_growth_purchase_roas_d29 | string | Native Growth day 29 purchase ROAS | The return on ad spend (ROAS) from Native Growth TikTok purchase events that occur within 720 hours of a click. |
#| native_growth_purchase_roas_d31 | string | Native Growth day 31 purchase ROAS | The return on ad spend (ROAS) from Native Growth TikTok purchase events that occur within 768 hours of a click. |
| Active | | | |
#| native_growth_active_by_conversion_time | string | Native Growth active by conversion time (TikTok) | Native Growth TikTok first launches. |
#| native_growth_cost_per_active_by_conversion_time | string | Native Growth cost per active by conversion time (TikTok) | Average cost per active. |
| Active by conversion time | | | |
#| native_growth_active | string | Native Growth active (TikTok) | Native Growth TikTok first launches. |
#| native_growth_cost_per_active | string | Native Growth cost per active (TikTok) | Average cost per active. |
| Launch | | | |
#| native_growth_unique_launch_app | string | Native Growth unique launch | Number of Native Growth unique non-first launches. |
#| native_growth_cost_per_unique_launch_app | string | Native Growth cost per unique launch | Average cost per unique launch. |
#| native_growth_launch_rate | string | Native Growth launch Rate (%) | Percentage of Native Growth non-first launch actions from all clicks attributed to your ad. |
#| native_growth_total_launch_event_count | string | Native Growth total launch | Native Growth non-first launch actions. |
#| native_growth_cost_per_launch_app | string | Native Growth cost per launch | Average cost for each Native Growth non-first launch. |
| Ad impressions | | | |
#| native_growth_unique_ad_impression_event | string | Native Growth unique ad impression event | Number of Native Growth unique ad impression event. |
#| native_growth_cost_per_unique_ad_impression_event | string | Native Growth cost per unique ad impression event | Average cost for each Native Growth unique ad impression event. |
#| native_growth_ad_impression_event_rate | string | Native Growth ad impression event rate | Percentage of Native Growth ad impression events from all clicks attributed to your ad. |
#| native_growth_total_ad_impression_event_count | string | Native Growth total ad impression events | Number of Native Growth ad impression events. |
#| native_growth_cost_per_ad_impression_event | string | Native Growth cost per ad impression event | Average cost for Native Growth each ad impression event. |
#| native_growth_total_ad_impression_value | string | Native Growth total ad impression value | Total value for Native Growth each ad impression event. |
#| native_growth_value_per_ad_impression_event | string | Native Growth value per ad impression event | Value for Native Growth each ad impression event. |
#| native_growth_ad_revenue_roas | string | Native Growth ad revenue ROAS | The return on ad spend (ROAS) from Native Growth ad revenue. |
#| native_growth_ad_revenue_event_count_d0 | string | Native Growth day 0 ad revenue | The number of Native Growth TikTok ad revenue events that occur within 24 hours of a click. |
#| native_growth_ad_revenue_value_d0 | string | Native Growth day 0 ad revenue value | The total value of all ad revenue events that occur within 24 hours of a click. |
#| native_growth_ad_revenue_value_d1 | string | Native Growth day 1 ad revenue value | The total value of all ad revenue events that occur within 48 hours of a click. |
#| native_growth_ad_revenue_value_d2 | string | Native Growth day 2 ad revenue value | The total value of all ad revenue events that occur within 72 hours of a click. |
#| native_growth_ad_revenue_value_d3 | string | Native Growth day 3 ad revenue value | The total value of all ad revenue events that occur within 96 hours of a click. |
#| native_growth_ad_revenue_value_d4 | string | Native Growth day 4 ad revenue value | The total value of all ad revenue events that occur within 120 hours of a click. |
#| native_growth_ad_revenue_value_d5 | string | Native Growth day 5 ad revenue value | The total value of all ad revenue events that occur within 144 hours of a click. |
#| native_growth_ad_revenue_value_d6 | string | Native Growth day 6 ad revenue value | The total value of all ad revenue events that occur within 168 hours of a click. |
#| native_growth_ad_revenue_value_d13 | string | Native Growth day 13 ad revenue value | The total value of all ad revenue events that occur within 336 hours of a click. |
#| native_growth_ad_revenue_value_d20 | string | Native Growth day 20 ad revenue value | The total value of all ad revenue events that occur within 504 hours of a click. |
#| native_growth_ad_revenue_value_d27 | string | Native Growth day 27 ad revenue value | The total value of all ad revenue events that occur within 672 hours of a click. |
#| native_growth_ad_revenue_value_d29 | string | Native Growth day 29 ad revenue value | The total value of all ad revenue events that occur within 720 hours of a click. |
#| native_growth_ad_revenue_value_d31 | string | Native Growth day 31 ad revenue value | The total value of all ad revenue events that occur within 768 hours of a click. |
#| native_growth_ad_revenue_roas_d0 | string | Native Growth day 0 ad revenue ROAS | The return on ad spend (ROAS) from Native Growth TikTok ad revenue events that occur within 24 hours of a click. |
#| native_growth_ad_revenue_roas_d1 | string | Native Growth day 1 ad revenue ROAS | The return on ad spend (ROAS) from Native Growth TikTok ad revenue events that occur within 48 hours of a click. |
#| native_growth_ad_revenue_roas_d2 | string | Native Growth day 2 ad revenue ROAS | The return on ad spend (ROAS) from Native Growth TikTok ad revenue events that occur within 72 hours of a click. |
#| native_growth_ad_revenue_roas_d3 | string | Native Growth day 3 ad revenue ROAS | The return on ad spend (ROAS) from Native Growth TikTok ad revenue events that occur within 96 hours of a click. |
#| native_growth_ad_revenue_roas_d4 | string | Native Growth day 4 ad revenue ROAS | The return on ad spend (ROAS) from Native Growth TikTok ad revenue events that occur within 120 hours of a click. |
#| native_growth_ad_revenue_roas_d5 | string | Native Growth day 5 ad revenue ROAS | The return on ad spend (ROAS) from Native Growth TikTok ad revenue events that occur within 144 hours of a click. |
#| native_growth_ad_revenue_roas_d6 | string | Native Growth day 6 ad revenue ROAS | The return on ad spend (ROAS) from Native Growth TikTok ad revenue events that occur within 168 hours of a click. |
#| native_growth_ad_revenue_roas_d13 | string | Native Growth day 13 ad revenue ROAS | The return on ad spend (ROAS) from Native Growth TikTok ad revenue events that occur within 336 hours of a click. |
#| native_growth_ad_revenue_roas_d20 | string | Native Growth day 20 ad revenue ROAS | The return on ad spend (ROAS) from Native Growth TikTok ad revenue events that occur within 504 hours of a click. |
#| native_growth_ad_revenue_roas_d27 | string | Native Growth day 27 ad revenue ROAS | The return on ad spend (ROAS) from Native Growth TikTok ad revenue events that occur within 672 hours of a click. |
#| native_growth_ad_revenue_roas_d29 | string | Native Growth day 29 ad revenue ROAS | The return on ad spend (ROAS) from Native Growth TikTok ad revenue events that occur within 720 hours of a click. |
#| native_growth_ad_revenue_roas_d31 | string | Native Growth day 31 ad revenue ROAS | The return on ad spend (ROAS) from Native Growth TikTok ad revenue events that occur within 768 hours of a click. |
| Subscriptions (TikTok) | | | |
#| native_growth_unique_subscribe_count | string | Native Growth unique subscribe | The number of Native Growth unique subscribe events on TikTok. |
#| native_growth_cost_per_unique_subscribe | string | Native Growth cost per unique subscribe | The average cost of Native Growth each unique subscribe event. |
#| native_growth_subscribe_rate | string | Native Growth subscribe rate (%) | The percentage of Native Growth subscribe events on TikTok out of the number of clicks your ads received. |
#| native_growth_total_subscribe_event_count | string | Native Growth total subscribe | The number of Native Growth subscribe events on TikTok. |
#| native_growth_cost_per_subscribe | string | Native Growth cost per subscribe | The average cost per Native Growth subscribe event on TikTok. |
#| native_growth_value_per_subscribe | string | Native Growth value per subscribe | The average value per Native Growth subscribe event on TikTok. |
#| native_growth_total_subscribe_value | string | Native Growth total subscribe value | The total value of Native Growth subscribe events on TikTok. |
#| native_growth_subscribe_value_d0 | string | Native Growth day 0 subscribe value | The total value of all subscribe events that occur within 24 hours of a click. |
#| native_growth_subscribe_value_d1 | string | Native Growth day 1 subscribe value | The total value of all subscribe events that occur within 48 hours of a click. |
#| native_growth_subscribe_value_d2 | string | Native Growth day 2 subscribe value | The total value of all subscribe events that occur within 72 hours of a click. |
#| native_growth_subscribe_value_d3 | string | Native Growth day 3 subscribe value | The total value of all subscribe events that occur within 96 hours of a click. |
#| native_growth_subscribe_value_d4 | string | Native Growth day 4 subscribe value | The total value of all subscribe events that occur within 120 hours of a click. |
#| native_growth_subscribe_value_d5 | string | Native Growth day 5 subscribe value | The total value of all subscribe events that occur within 144 hours of a click. |
#| native_growth_subscribe_value_d6 | string | Native Growth day 6 subscribe value | The total value of all subscribe events that occur within 168 hours of a click. |
#| native_growth_subscribe_value_d13 | string | Native Growth day 13 subscribe value | The total value of all subscribe events that occur within 336 hours of a click. |
#| native_growth_subscribe_value_d20 | string | Native Growth day 20 subscribe value | The total value of all subscribe events that occur within 504 hours of a click. |
#| native_growth_subscribe_value_d27 | string | Native Growth day 27 subscribe value | The total value of all subscribe events that occur within 672 hours of a click. |
#| native_growth_subscribe_value_d29 | string | Native Growth day 29 subscribe value | The total value of all subscribe events that occur within 720 hours of a click. |
#| native_growth_subscribe_value_d31 | string | Native Growth day 31 subscribe value | The total value of all subscribe events that occur within 768 hours of a click. |
```

### Offline metrics
Offline metrics measure offline actions attributed to ads, such as completed purchases in physical stores.

> <span style="color:DodgerBlue">**Note**</span><br>
> Offline metrics are supported for any of the following dimension groupings:
> - <strong>one</strong> ID dimension (`advertiser_id`/`campaign_id`/`adgroup_id`/`ad_id`)
> - <strong>one</strong> ID dimension (`advertiser_id`/`campaign_id`/`adgroup_id`/`ad_id`) and the time dimension `stat_time_day`.

 ```xtable
| Field {34%}| Type{8%}| Description{20%}| Detail{38%}|
|---|---|---|---|
| CRM Event | | | |
#| offline_total_crm_events | string | CRM events | Number of CRM events attributed to your ads. |
#| offline_cost_per_crm_event | string | Cost per CRM Event | Average cost per CRM event. |
#| offline_crm_event_rate | string | CRM Event Rate (%) | Percentage of CRM events out of all click events.|
#| offline_value_per_crm_event | string | Value per CRM Event | Average value returned from each CRM event.  |
#| offline_crm_event_value | string | CRM event value | Total value returned from all CRM events. |
| Purchase | | | |
#| offline_shopping_events | string | Purchases (offline) | The number of offline purchase actions attributed to your ads. |
#| cost_per_offline_shopping_event | string | Cost per purchase (offline) | The average cost per offline purchase action attributed to your ads. |
#| offline_shopping_event_rate | string | Unique purchase rate (offline) (%) | The percentage of offline purchase actions from all clicks attributed to your ads. |
#| value_per_offline_shopping_event | string | Value per purchase (offline) | The average value per offline purchase action attributed to your ads. |
#| offline_shopping_events_value | string | Purchase value (offline) | The total value of offline purchase actions attributed to your ads. |
| Purchase ROAS | | | |
#| offline_shopping_events_roas | string | Purchase ROAS (offline) | The return on ad spend (ROAS) from offline purchase actions. |
| Contact | | | |
#| offline_contact_events | string | Contacts (offline) | The number of offline contact actions attributed to your ads. |
#| cost_per_offline_contact_event | string | Cost per contact (offline) | The average cost per offline contact action attributed to your ads. |
#| offline_contact_event_rate | string | Unique contact rate (offline) (%) | The percentage of offline contact actions from all clicks attributed to your ads. |
#| value_per_offline_contact_event | string | Value per contact (offline) | The average value per offline contact action attributed to your ads. |
#| offline_contact_events_value | string | Contact value (offline) | The total value of offline contact actions attributed to your ads. |
| Subscribe | | | |
#| offline_subscribe_events | string | Subscriptions (offline) | The number of offline subscribe actions attributed to your ads. |
#| cost_per_offline_subscribe_event | string | Cost per subscription (offline) | The average cost per offline subscribe action attributed to your ads. |
#| offline_subscribe_event_rate | string | Unique subscription rate (offline) (%) | The percentage of offline subscribe actions from all clicks attributed to your ads. |
#| value_per_offline_subscribe_event | string | Value per subscription (offline) | The average value per offline subscribe action attributed to your ads. |
#| offline_subscribe_events_value | string | Subscription value (offline) | The total value of offline subscribe actions attributed to your ads. |
| Lead | | | |
#| offline_form_events | string | Form submissions (offline) | The number of offline lead actions attributed to your ads. |
#| cost_per_offline_form_event | string | Cost per form submitted (offline) | The average cost per offline lead action attributed to your ads. |
#| offline_form_event_rate | string | Unique form submission rate (offline) (%) | The percentage of offline lead actions from all clicks attributed to your ads. |
#| value_per_offline_form_event | string | Value per form submitted (offline) | The average value per offline lead attributed to your ads. |
#| offline_form_events_value | string | Form submission value (offline) | The total value of offline lead actions attributed to your ads. |
| Add payment info | | | |
#| offline_add_payment_info_events | string | Payment info adds (offline) | The number of offline add payment info actions attributed to your ads. |
#| cost_per_offline_add_payment_info_event | string | Cost per payment info add (offline) | The average cost per offline add payment info action attributed to your ads. |
#| offline_add_payment_info_event_rate | string | Unique payment info add rate (offline) (%) | The percentage of offline add payment info actions from all clicks attributed to your ads. |
#| value_per_offline_add_payment_info_event | string | Value per payment info add (offline) | The average value per offline add payment info action attributed to your ads. |
#| offline_add_payment_info_events_value | string | Payment info add value (offline) | The total value of offline add payment info actions attributed to your ads. |
| Add to cart | | | |
#| offline_add_to_cart_events | string | Adds to cart (offline) | The number of offline add to cart actions attributed to your ads. |
#| cost_per_offline_add_to_cart_event | string | Cost per add to cart (offline) | The average cost per offline add to cart action attributed to your ads. |
#| offline_add_to_cart_event_rate | string | Unique add to cart rate (offline) (%) | The percentage of offline add to cart actions from all clicks attributed to your ads. |
#| value_per_offline_add_to_cart_event | string | Value per add to cart (offline) | The average value per offline add to cart action attributed to your ads. |
#| offline_add_to_cart_events_value | string | Add to cart value (offline) | The total value of offline add to cart actions attributed to your ads. |
| Add to wishlist | | | |
#| offline_add_to_wishlist_events | string | Adds to wishlist (offline) | The number of offline add to wishlist actions attributed to your ads. |
#| cost_per_offline_add_to_wishlist_event | string | Cost per add to wishlist (offline) | The average cost per offline add to wishlist action attributed to your ads. |
#| offline_add_to_wishlist_event_rate | string | Unique add to wishlist rate (offline) (%) | The percentage of offline add to wishlist actions from all clicks attributed to your ads. |
#| value_per_offline_add_to_wishlist_event | string | Value per add to wishlist (offline) | The average value per offline add to wishlist action attributed to your ads. |
#| offline_add_to_wishlist_events_value | string | Add to wishlist value (offline) | The total value of offline add to wishlist actions attributed to your ads. |
| Click button | | | |
#| offline_click_button_events | string | Button clicks (offline) | The number of offline click button actions attributed to your ads. |
#| cost_per_offline_click_button_event | string | Cost per button click (offline) | The average cost per offline click button action attributed to your ads. |
#| offline_click_button_event_rate | string | Unique button click rate (offline) (%) | The percentage of offline click button actions from all clicks attributed to your ads. |
#| value_per_offline_click_button_event | string | Value per button click (offline) | The average value per offline click button action attributed to your ads. |
#| offline_click_button_events_value | string | Button click value (offline) | The total value of offline click button actions attributed to your ads. |
| Registration | | | |
#| offline_complete_registration_events | string | Registrations (offline) | The number of offline complete registration actions attributed to your ads. |
#| cost_per_offline_complete_registration_event | string | Cost per registration (offline) | The average cost per offline complete registration action attributed to your ads. |
#| offline_complete_registration_event_rate | string | Unique registration rate (offline) (%) | The percentage of offline complete registration actions from all clicks attributed to your ads. |
#| value_per_offline_complete_registration_event | string | Value per registration (offline) | The average value per offline complete registration action attributed to your ads. |
#| offline_complete_registration_events_value | string | Registration value (offline) | The total value of offline complete registration actions attributed to your ads. |
| Download | | | |
#| offline_download_events | string | Downloads (offline) | The number of offline download actions attributed to your ads. |
#| cost_per_offline_download_event | string | Cost per download (offline) | The average cost per offline download action attributed to your ads. |
#| offline_download_event_rate | string | Unique download rate (offline) (%) | The percentage of offline download actions from all clicks attributed to your ads. |
#| value_per_offline_download_event | string | Value per download (offline) | The average value per offline download action attributed to your ads. |
#| offline_download_events_value | string | Download value (offline) | The total value of offline download actions attributed to your ads. |
| Initiate checkout  | | | |
#| offline_initiate_checkout_events | string | Checkouts initiated (offline) | The number of offline initiate checkout actions attributed to your ads. |
#| cost_per_offline_initiate_checkout_event | string | Cost per checkout initiated (offline) | The average cost per offline initiate checkout action attributed to your ads. |
#| offline_initiate_checkout_event_rate | string | Unique checkout initiation rate (offline) (%) | The percentage of offline initiate checkout actions from all clicks attributed to your ads. |
#| value_per_offline_initiate_checkout_event | string | Value per checkout initiated (offline) | The average value per offline initiate checkout action attributed to your ads. |
#| offline_initiate_checkout_events_value | string | Checkout initiation value (offline) | The total value of offline initiate checkout actions attributed to your ads. |
| Place order | | | |
#| offline_place_order_events | string | Orders placed (offline) | The number of offline place order actions attributed to your ads. |
#| cost_per_offline_place_order_event | string | Cost per order placed (offline) | The average cost per offline place order action attributed to your ads. |
#| offline_place_order_event_rate | string | Unique orders placed rate (offline) (%) | The percentage of offline place order actions from all clicks attributed to your ads. |
#| value_per_offline_place_order_event | string | Value per order placed (offline) | The average value per offline place order action attributed to your ads. |
#| offline_place_order_events_value | string | Orders placed value (offline) | The total value of offline place order actions attributed to your ads. |
| Search | | | |
#| offline_search_events | string | Searches (offline) | The number of offline search actions attributed to your ads. |
#| cost_per_offline_search_event | string | Cost per search (offline) | The average cost per offline search action attributed to your ads. |
#| offline_search_event_rate | string | Unique search rate (offline) (%) | The percentage of offline search actions from all clicks attributed to your ads. |
#| value_per_offline_search_event | string | Value per search (offline) | The average value per offline search action attributed to your ads. |
#| offline_search_events_value | string | Search value (offline) | The total value of offline search actions attributed to your ads. |
| View content | | | |
#| offline_view_content_events | string | Content views (offline) | The number of offline view content actions attributed to your ads. |
#| cost_per_offline_view_content_event | string | Cost per content view (offline) | The average cost per offline view content action attributed to your ads. |
#| offline_view_content_event_rate | string | Unique content view rate (offline) (%) | The percentage of offline view content actions from all clicks attributed to your ads. |
#| value_per_offline_view_content_event | string | Value per content view (offline) | The average value per offline view content action attributed to your ads. |
#| offline_view_content_events_value | string | Content view value (offline) | The total value of offline view content actions attributed to your ads. |
| Preferred leads | | | |
#| offline_preferred_leads | string | Preferred leads (offline) | Number of preferred leads events attributed to your TikTok ads. |
#| offline_cost_per_preferred_lead | string | Cost per preferred leads (offline) | Average cost per preferred lead event attributed to your TikTok ads. |
#| offline_preferred_lead_rate | string | Preferred leads rate (offline) (%) | Percentage of preferred leads events out of all click events attributed to your TikTok ads. |
| Find location | | | |
#| offline_total_find_location | string | Total find location (offline) | The number of offline find location events attributed to your TikTok ads. |
#| offline_cost_per_find_location | string | Cost per find location (offline) | The average cost of each offline find location event attributed to your TikTok ads. |
#| offline_find_location_rate | string | Find location rate (offline) | The percentage of offline find location events out of all click events attributed to your TikTok ads. |
#| offline_value_per_find_location | string | Value per find location (offline) | The average value returned offline from each find location event attributed to your TikTok ads. |
#| offline_total_find_location_value | string | Total find location value (offline) | The total value returned from all offline find location events attributed to your TikTok ads. |
| Schedule | | | |
#| offline_total_schedule | string | Total schedule (offline) | The number of offline schedule events attributed to your TikTok ads. |
#| offline_cost_per_schedule | string | Cost per schedule (offline) | The average cost of each offline schedule event attributed to your TikTok ads. |
#| offline_schedule_rate | string | Schedule rate (offline) | The percentage of offline schedule events out of all click events attributed to your TikTok ads. |
#| offline_value_per_schedule | string | Value per schedule (offline) | The average value returned from each offline schedule event attributed to your TikTok ads. |
#| offline_total_schedule_value | string | Total schedule value (offline) | The total value returned from all offline schedule events attributed to your TikTok ads. |
| Customize product | | | |
#| offline_total_customize_product | string | Total customize product (offline) | The number of offline customize product events attributed to your TikTok ads. |
#| offline_cost_per_customize_product | string | Cost per customize product (offline) | The average cost of each offline customize product event attributed to your TikTok ads. |
#| offline_customize_product_rate | string | Customize product rate (offline) | The percentage of offline customize product events out of all click events attributed to your TikTok ads. |
#| offline_value_per_customize_product | string | Value per customize product (offline) | The average value returned from each offline customize product event attributed to your TikTok ads. |
#| offline_total_customize_product_value | string | Total customize product value (offline) | The total value returned from all offline customize product events attributed to your TikTok ads. |
| Custom event | | | |
#| offline_total_custom_events | string | Custom events (offline) | Number of custom offline events attributed to your ads. |
#| offline_cost_per_custom_event | string | Cost per custom event (offline) | Average cost per custom offline event attributed to your ads. |
#| offline_custom_event_rate | string | Custom event rate (offline) (%) | Percentage of custom offline events from all clicks attributed to your ads. |
#| offline_value_per_custom_event | string | Value per custom event (offline) | Average value per custom offline event attributed to your ads. |
#| offline_total_custom_event_value | string | Custom event value (offline) | Total value of custom offline events attributed to your ads. |
```

### Messaging metrics
Messaging metrics measure conversations initiated through TikTok or instant messaging apps as a result of ads. 

> <span style="color:DodgerBlue">**Note**</span><br>
> Messaging metrics are supported for any of the following dimension groupings:
> - <strong>one</strong> ID dimension (`advertiser_id`/`campaign_id`/`adgroup_id`/`ad_id`)
> - <strong>one</strong> ID dimension (`advertiser_id`/`campaign_id`/`adgroup_id`/`ad_id`) and the time dimension `stat_time_day`.

```xtable
| Field {40%}| Type{8%}| Description{18%}| Detail{34%}|
|---|---|---|---|
| Conversations (TikTok direct message) | | | |
#| messaging_total_conversation_tiktok_direct_message | string | Conversations (TikTok direct message) | Number of TikTok direct message conversations attributed to ads running on a TikTok-owned property. |
#| messaging_cost_per_conversation_tiktok_direct_message | string | Cost per conversation (TikTok direct message) | Average cost of each TikTok direct message conversation event attributed to ads running on a TikTok-owned property. |
#| messaging_conversation_rate_tiktok_direct_message | string | Conversation rate (TikTok direct message) (%) | Percentage of TikTok direct message conversations that occurred within a TikTok-owned property (out of all click events). |
| Conversations (Instant messaging app) | | | |
#| messaging_total_conversation_instant_messaging_app | string | Conversations (Instant messaging app) | Number of instant messaging app conversation started events attributed to your TikTok ads. |
#| messaging_cost_per_conversation_instant_messaging_app | string | Cost per conversation (Instant messaging app) | Average cost per instant messaging app conversation started event attributed to your TikTok ads. |
#| messaging_conversation_rate_instant_messaging_app | string | Conversation rate (Instant messaging app) (%) | Percentage of instant messaging app conversation started out of all click events attributed to your TikTok ads. |
```

### Shop metrics 
Shop metrics measure conversion actions made through TikTok Shop.
> <span style="color:DodgerBlue">**Note**</span><br>
> Shop metrics are supported for any of the following dimension groupings:
> - <strong>one</strong> ID dimension (`advertiser_id`/`campaign_id`/`adgroup_id`/`ad_id`)
> - <strong>one</strong> ID dimension (`advertiser_id`/`campaign_id`/`adgroup_id`/`ad_id`) and the time dimension `stat_time_day`.

```xtable
| Field {34%}| Type{8%}| Description{20%}| Detail{38%}|
|---|---|---|---|
| ROAS | | | |
#| onsite_shopping_roas | string | ROAS (Shop) | The return on ad spend (ROAS) from TikTok Shop gross revenue attributed to your ads. |
| Purchase | | | |
#| onsite_shopping | string | Purchases (Shop) | Number of Shop order submission actions attributed to your ads. |
#| cost_per_onsite_shopping | string | Cost per purchase (Shop) | Average cost per Shop purchase attributed to your ads. |
#| onsite_shopping_rate | string | Purchase rate (Shop) | Percentage of Shop purchases from clicks on your ads. |
#| value_per_onsite_shopping | string | Average order value (Shop) | Average order value per Shop purchase attributed to your ads. |
#| total_onsite_shopping_value | string | Gross revenue (Shop) | Gross revenue of Shop orders attributed to your ads. It's the amount people pay, less any sales taxes, plus any product discounts provided to them by Shop platform. |
| Purchases by order submission time | | | |
#| shop_total_purchase_by_order_submission | string | Purchases (Shop) by order submission time| The number of Shop order submission actions attributed to your ads. |
#| shop_gross_revenue_by_order_submission | string | Gross revenue (Shop) by order submission time | The gross revenue of Shop orders attributed to your ads. It's the amount people pay, less any sales taxes, plus any product discounts provided to them by Shop platform. |
| Items purchased | | | |
#| shop_total_items_purchased | string | Items purchased (Shop) | The number of Shop items sold attributed to your ads. |
| Checkouts initiated | | | |
#| onsite_initiate_checkout_count | string | Checkouts initiated (Shop) | Number of initiated checkout actions in Shop attributed to your ads, such as clicks on Buy now and Buy with coupon buttons on your product pages. |
#| cost_per_onsite_initiate_checkout_count | string | Cost per checkout initiated (Shop) | Average cost per Shop initiated checkout action attributed to your ads. |
#| onsite_initiate_checkout_count_rate | string | Checkout initiation rate (Shop) | Percentage of Shop initiated checkout actions from clicks on your ads. |
#| value_per_onsite_initiate_checkout_count | string | Value per checkout initiated (Shop) | Average value per Shop initiated checkout action attributed to your ads. |
#| total_onsite_initiate_checkout_count_value | string | Checkout initiation value (Shop) | Total value of Shop initiated checkout actions attributed to your ads. |
| Product page views | | | |
#| onsite_on_web_detail | string | Product page views (Shop) | Number of Shop product detail page views attributed to your ads. |
#| cost_per_onsite_on_web_detail | string | Cost per product page view (Shop) | Average cost per Shop product detail page view attributed to your ads. |
#| onsite_on_web_detail_rate | string | Product page view rate (Shop) (%) | Percentage of Shop product detail page views from clicks on your ads. |
#| value_per_onsite_on_web_detail | string | Value per product page view (Shop) | Average value per Shop product detail page view attributed to your ads. |
#| total_onsite_on_web_detail_value | string | Product page view value (Shop) | Total value of Shop product detail page views attributed to your ads. |
| Add to cart | | | |
#| onsite_on_web_cart | string | Add to cart (Shop) | Number of Shop add to cart actions attributed to your ads. |
#| cost_per_onsite_on_web_cart | string | Cost per add to cart (Shop) | Average cost per Shop add to cart action attributed to your ads. |
#| onsite_on_web_cart_rate | string | Add to cart rate (Shop) (%) | Percentage of Shop add to cart actions from clicks on your ads. |
#| value_per_onsite_on_web_cart | string | Value per add to cart (Shop) | Average value per Shop add to cart action attributed to your ads. |
#| total_onsite_on_web_cart_value | string | Add to cart value (Shop) | Total value of Shop add to cart actions attributed to your ads. |
```

###  Attribution metrics 
Attribution metrics measure events attributed to ad impressions, clicks, or focused views (engaged views).

```xtable
| Field {34%}| Type{8%}| Description{20%}| Detail{38%}|
| --- | --- | --- | --- |
| Conversion | | | |
#| vta_conversion | string | VTA conversions | The number of conversion events attributed to an ad impression. |
#| cost_per_vta_conversion | string | Cost per VTA conversion | The average cost per each conversion event attributed to an ad impression. |
#| cta_conversion | string | CTA conversions | The number of conversion events attributed to a click on your ad. |
#| cost_per_cta_conversion | string | Cost per CTA conversion | The average cost per each conversion event attributed to a click on your ad. |
#| engaged_view_through_conversions | string | EVTA conversions | Number of conversions attributed to engaged views. |
#| cost_per_engaged_view_through_conversion | string | Cost per EVTA conversion | Average cost per conversion attributed to an engaged view.The average cost of each conversion that is attributed to an engaged view.|
| App install | | | |
#| vta_app_install | string | VTA app installs | The number of app install events attributed to an ad impression. |
#| cost_per_vta_app_install | string | Cost per VTA app install | The average cost per each app install event attributed to an ad impression. |
#| cta_app_install | string | CTA app installs | The number of app install events attributed to a click on your ad. |
#| cost_per_cta_app_install | string | Cost per CTA app install | The average cost per each app install event attributed to a click on your ad. |
#| evta_app_install | string | EVTA app installs | The number of app install actions attributed to engaged views of your ad. <br><br><p><span style="color:darkred"><b>Note</b></span>: The EVTA metrics can only be used with the following dimensions: <ul><li>`advertiser_id` </li><li>`campaign_id` </li><li>`adgroup_id` </li><li>`ad_id`</li><li>`stat_time_day` </li></ul>|
#| cost_per_evta_app_install | string | Cost per EVTA app install | The average cost per app install action attributed to engaged views of your ad. |
| Registration | | | |
#| vta_registration | string | VTA registrations | Number of registration events attributed to an ad impression based on information received from your measurement partner. |
#| cost_per_vta_registration | string | Cost per VTA registration | Average cost per registration event attributed to an ad impression. |
#| cta_registration | string | CTA registrations | Number of in-app registration events attributed to a click on your ad based on information received from your measurement partner. |
#| cost_per_cta_registration | string | Cost per CTA registration | Average cost for an in-app registration event attributed to a click on your ad. |
#| evta_registration | string | EVTA registrations | The number of registration actions attributed to engaged views of your ad. |
#| cost_per_evta_registration | string | Cost per EVTA registration | The average cost per registration action attributed to engaged views of your ad. |
| Purchase (app)| | | |
#| vta_purchase | string | VTA purchases (app) | Number of in-app purchase events attributed to an ad impression based on information received from your measurement partner. |
#| cost_per_vta_purchase | string | Cost per VTA purchase (app) | Average cost per in-app purchase event attributed to an ad impression. |
#| cta_purchase | string | CTA purchases (app) | Number of in-app purchase events attributed to clicks on your ad based on information received from your measurement partner. |
#| cost_per_cta_purchase | string | Cost per CTA purchase (app) | Average cost per in-app purchase event attributed to a click on your ad. |
#| evta_purchase | string | EVTA purchases (app) | The number of in-app purchase actions attributed to engaged views of your ad. |
#| cost_per_evta_purchase | string | Cost per EVTA purchase (app) | The average cost per in-app purchase action attributed to engaged views of your ad. |
| Purchase (website) | | | |
#| vta_complete_payment | string | VTA purchases (website) | Website purchase events attributed to someone only viewing your ad. |
#| cost_per_vta_payments_completed | string | Cost per VTA purchase (website) | Average cost of each website purchase event attributed to someone only viewing your ad. |
#| evta_payments_completed | string | EVTA purchases (website) | The number of website purchase actions attributed to engaged views of your ad. |
#| cost_per_evta_payments_completed | string | Cost per EVTA purchase (website) | The average cost per website purchase action attributed to engaged views of your ad. |
| Purchase value | | | |
#| vta_complete_payment_value | string | VTA purchase value | Total value of purchase events attributed to someone only viewing your ad. |
| Purchase ROAS | | | |
#| vta_complete_payment_roas | string | VTA purchase ROAS | Return on ad spend (ROAS) from purchase events attributed to someone only viewing your ad.|
```

# SKAN metrics
**SKAN metrics are data for SKAN Dedicated Campaigns**. Learn more about [Dedicated Campaign quota](https://business-api.tiktok.com/portal/docs?id=1740029173531649#item-link-Dedicated%20Campaign%20quota) and [Reporting metrics for Dedicated Campaigns](https://business-api.tiktok.com/portal/docs?id=1740029173531649#item-link-Reporting%20metrics%20for%20Dedicated%20Campaigns). SKAN metrics support campaign, ad group, and ad levels, and do not support hourly data. 

To determine whether a Dedicated Campaign is a SKAN Dedicated Campaign, use [/campaign/get/](https://business-api.tiktok.com/portal/docs?id=1739315828649986) and check whether the returned `disable_skan_campaign` is `false`.

> <span style="color: DodgerBlue">**Note**</span><br>SKAN metrics will only display values for SKAN Dedicated Campaigns. For non-SKAN Dedicated Campaigns and regular campaigns, they will display `0`.

## Core metrics (SKAN)
Core metrics provide fundamental insights into your advertising performance, covering essential aspects such as cost and impressions.
```xtable
| Field {30%}| Description {25%} | Details{45%} |
|---|---|---|
| skan_result | Results (SKAN) | Number of times your ad resulted in an intended outcome based on your campaign objective and optimization goal. |
| skan_cost_per_result | Cost per result (SKAN) | Average cost per each result from your ads. |
| skan_result_rate | Result rate (SKAN) | Percentage of results that happened out of all impressions on your ads. |
| skan_conversion | Conversions (SKAN) | Number of times your ad resulted in an intended outcome based on your optimization event. |
| skan_cost_per_conversion | Cost per conversion (SKAN) | Average amount you spent on a conversion. |
| skan_conversion_rate | Conversion rate (SKAN, clicks) | Percentage of conversions you received out of all destination clicks on your ads. |
| skan_conversion_rate_v2 | Conversion rate (SKAN) | Percentage of conversions you received out of all impressions on your ads. |
| skan_click_time_conversion | Conversions (SKAN click time) | The number of times your ad achieved an outcome based on the objective and settings you selected. Data may be partial due to SKAdNetwork(SKAN) limitations. |
| skan_click_time_cost_per_conversionn | CPA (SKAN click time) | The average amount of money you've spent on a conversion. Data may be partial due to SKAdNetwork(SKAN) limitations. |
| skan_click_time_conversion_rate | CVR (SKAN click time, clicks) | The percentage of conversions from all clicks of your ads. Data may be incomplete due to SKAdNetwork (SKAN) limitations. (Time of events reported is based on modeled results. This metric is not available at the ad level.)<br> <br><p><span style="color:darkred"><b>Note</b></span>: Starting late October, 2023, the calculation logic for this metric will be updated to be impression-based (the same as `skan_click_time_conversion_rate_v2`). To ensure a smooth API integration and avoid disruptions caused by the change in calculation logic, we recommend you switch to using the impression-based metric `skan_click_time_conversion_rate_v2` as soon as possible.  |
| skan_click_time_conversion_rate_v2 | CVR (SKAN click time, impressions) | The percentage of conversions from all impressions on your ads. Data may be incomplete due to SKAdNetwork (SKAN) limitations. (Time of events reported is based on modeled results. This metric is not available at the ad level.) |
```

## App metrics (SKAN)
App metrics measure actions taken in relation to mobile apps, such as installations and registrations attributed to ads. 

```xtable
| Field {30%}| Description {25%} | Details{45%} |
|---|---|---|
| App install | | |
#| skan_app_install | App install (SKAN) | Number of unique app install events attributed to your ads. |
#| skan_cost_per_app_install | Cost per app install (SKAN) | Average cost per unique app install event. Data may be incomplete due to SKAdNetwork (SKAN) limitations. |
| App install (SKAN Privacy Withheld) | | |
#| skan_app_install_withheld | App Installs (SKAN Privacy Withheld) | Number of unique app install events attributed to your ads, with withheld values due to Apple's privacy threshold. |
| Registration | | |
#| skan_registration | Unique registrations (SKAN) | Number of unique registration events attributed to your ads. Data may be incomplete due to SKAdNetwork (SKAN) limitations. |
#| skan_cost_per_registration | Cost per unique registration (SKAN) | Average cost per unique registration event. Data may be incomplete due to SKAdNetwork (SKAN) limitations. |
#| skan_registration_rate | Unique registration rate (SKAN) | Percentage of unique registration events out of all app install events. Data may be incomplete due to SKAdNetwork (SKAN) limitations. |
#| skan_total_registration | Registrations (SKAN) | Number of in-app registration events attributed to your ads. Data may be incomplete due to SKAdNetwork (SKAN) limitations. |
#| skan_cost_per_total_registration | Cost per registration (SKAN) | Average cost per registration event. Data may be incomplete due to SKAdNetwork (SKAN) limitations. |
| Purchase | | |
#| skan_purchase | Unique purchases (SKAN) | Number of unique purchase events attributed to your ads. Data may be incomplete due to SKAdNetwork (SKAN) limitations. |
#| skan_cost_per_purchase | Cost per unique purchase (SKAN) | Average cost per unique purchase event. Data may be incomplete due to SKAdNetwork (SKAN) limitations. |
#| skan_purchase_rate | Unique purchase rate (%) (SKAN) | Percentage of unique purchase events out of all app install events. Data may be incomplete due to SKAdNetwork (SKAN) limitations. |
#| skan_total_purchase | Purchases (SKAN) | Number of purchase events attributed to your ads. Data may be incomplete due to SKAdNetwork (SKAN) limitations. |
#| skan_cost_per_total_purchase | Cost per purchase (SKAN) | Average cost per purchase event. Data may be incomplete due to SKAdNetwork (SKAN) limitations. |
#| skan_total_purchase_value | Purchase value (SKAN) | Total value returned from all purchase events. Data may be incomplete due to SKAdNetwork (SKAN) limitations. |
#| skan_total_repetitive_active_pay_roas | Purchase ROAS (SKAN) | Total return on ad spend (ROAS) from purchase events. Data may be incomplete due to SKAdNetwork (SKAN) limitations. |
| Add to cart | | |
#| skan_add_to_cart | Unique adds to cart (SKAN) | Number of unique add to cart events attributed to your ads. Data may be incomplete due to SKAdNetwork (SKAN) limitations. |
#| skan_cost_per_add_to_cart | Cost per unique add to cart (SKAN) | Average cost per unique add to cart event. Data may be incomplete due to SKAdNetwork (SKAN) limitations. |
#| skan_add_to_cart_rate | Unique add to cart rate (SKAN) | Percentage of unique add to cart events out of all app install events. Data may be incomplete due to SKAdNetwork (SKAN) limitations. |
#| skan_total_add_to_cart | Adds to cart (SKAN) | Number of add to cart events attributed to your ads. Data may be incomplete due to SKAdNetwork (SKAN) limitations. |
#| skan_cost_per_total_add_to_cart | Cost per add to cart (SKAN) | Average cost per add to cart event. Data may be incomplete due to SKAdNetwork (SKAN) limitations. |
#| skan_total_add_to_cart_value | Add to cart value (SKAN) | Total value returned from all add to cart events. Data may be incomplete due to SKAdNetwork (SKAN) limitations. |
| Checkout | | |
#| skan_checkout | Unique checkouts (SKAN) | Number of unique checkout events attributed to your ads. Data may be incomplete due to SKAdNetwork (SKAN) limitations. |
#| skan_cost_per_checkout | Cost per unique checkout (SKAN) | Average cost per unique checkout event. Data may be incomplete due to SKAdNetwork (SKAN) limitations. |
#| skan_checkout_rate | Unique checkout rate (SKAN) | Percentage of unique checkout events out of all app install events. Data may be incomplete due to SKAdNetwork (SKAN) limitations. |
#| skan_total_checkout | Checkouts (SKAN) | Number of checkout events attributed to your ads. Data may be incomplete due to SKAdNetwork (SKAN) limitations. |
#| skan_cost_per_total_checkout | Cost per checkout (SKAN) | Average cost per checkout event. Data may be incomplete due to SKAdNetwork (SKAN) limitations. |
#| skan_total_checkout_value | Checkout value (SKAN) | Total value returned from all checkout events. Data may be incomplete due to SKAdNetwork (SKAN) limitations. |
| View content | | |
#| skan_view_content | Unique content views (SKAN) | Number of unique view content events attributed to your ads. Data may be incomplete due to SKAdNetwork (SKAN) limitations. |
#| skan_cost_per_view_content | Cost per unique content view (SKAN) | Average cost per unique view content event. Data may be incomplete due to SKAdNetwork (SKAN) limitations. |
#| skan_view_content_rate | Unique content view rate (SKAN) | Percentage of unique view content events out of all app install events. Data may be incomplete due to SKAdNetwork (SKAN) limitations. |
#| skan_total_view_content | Content views (SKAN) | Number of view content events attributed to your ads. Data may be incomplete due to SKAdNetwork (SKAN) limitations. |
#| skan_cost_per_total_view_content | Cost per content view (SKAN) | Average cost per view content event. Data may be incomplete due to SKAdNetwork (SKAN) limitations. |
#| skan_total_view_content_value | Content view value (SKAN) | Total value returned from all view content events. Data may be incomplete due to SKAdNetwork (SKAN) limitations. |
| Add payment info | | |
#| skan_add_payment_info | Unique payment info adds (SKAN) | Number of unique add payment info events attributed to your ads. Data may be incomplete due to SKAdNetwork (SKAN) limitations. |
#| skan_cost_per_add_payment_info | Cost per unique payment info add (SKAN) | Average cost per unique add payment info event. Data may be incomplete due to SKAdNetwork (SKAN) limitations. |
#| skan_add_payment_info_rate | Unique payment info add rate (SKAN) | Percentage of unique add payment info events out of all app install events. Data may be incomplete due to SKAdNetwork (SKAN) limitations. |
#| skan_total_add_payment_info | Payment info adds (SKAN) | Number of add payment info events attributed to your ads. Data may be incomplete due to SKAdNetwork (SKAN) limitations. |
#| skan_cost_total_add_payment_info | Cost per payment info add (SKAN) | Average cost per add payment info event. Data may be incomplete due to SKAdNetwork (SKAN) limitations. |
| Add to wishlist | | |
#| skan_add_to_wishlist | Unique adds to wishlist (SKAN) | Number of unique add to wishlist events attributed to your ads. Data may be incomplete due to SKAdNetwork (SKAN) limitations. |
#| skan_cost_per_add_to_wishlist | Cost per unique add to wishlist (SKAN) | Average cost per unique add to wishlist event. Data may be incomplete due to SKAdNetwork (SKAN) limitations. |
#| skan_add_to_wishlist_rate | Unique add to wishlist rate (SKAN) | Percentage of unique add to wishlist events out of all app install events. Data may be incomplete due to SKAdNetwork (SKAN) limitations. |
#| skan_total_add_to_wishlist | Adds to wishlist (SKAN) | Number of add to wishlist events attributed to your ads. Data may be incomplete due to SKAdNetwork (SKAN) limitations. |
#| skan_cost_per_total_add_to_wishlist | Cost per add to wishlist (SKAN) | Average cost per add to wishlist event. Data may be incomplete due to SKAdNetwork (SKAN) limitations. |
#| skan_total_add_to_wishlist_value | Add to wishlist value (SKAN) | Total value returned from all add to wishlist events. Data may be incomplete due to SKAdNetwork (SKAN) limitations. |
| Launch app | | |
#| skan_launch_app | Unique app launches (SKAN) | Number of unique launch app events attributed to your ads. Data may be incomplete due to SKAdNetwork (SKAN) limitations. |
#| skan_cost_per_launch_app | Cost per unique app launch (SKAN) | Average cost per unique launch app event. Data may be incomplete due to SKAdNetwork (SKAN) limitations. |
#| skan_launch_app_rate | Unique app launch rate (SKAN) | Percentage of unique launch app events out of all app install events. Data may be incomplete due to SKAdNetwork (SKAN) limitations. |
#| skan_total_launch_app | App launches (SKAN) | Number of launch app events attributed to your ads. Data may be incomplete due to SKAdNetwork (SKAN) limitations. |
#| skan_cost_per_total_launch_app | Cost per app launch (SKAN) | Average cost per launch app event. Data may be incomplete due to SKAdNetwork (SKAN) limitations. |
| Complete tutorial | | |
#| skan_complete_tutorial | Unique tutorials completed (SKAN) | Number of unique complete tutorial events attributed to your ads. Data may be incomplete due to SKAdNetwork (SKAN) limitations. |
#| skan_cost_per_complete_tutorial | Cost per unique tutorial completed (SKAN) | Average cost per unique complete tutorial event. Data may be incomplete due to SKAdNetwork (SKAN) limitations. |
#| skan_complete_tutorial_rate | Unique tutorial completion rate (SKAN) | Percentage of unique complete tutorial events out of all app install events. Data may be incomplete due to SKAdNetwork (SKAN) limitations. |
#| skan_total_complete_tutorial | Tutorials completed (SKAN) | Number of complete tutorial events attributed to your ads. Data may be incomplete due to SKAdNetwork (SKAN) limitations. |
#| skan_cost_per_total_complete_tutorial | Cost per tutorial completed (SKAN) | Average cost per complete tutorial event. Data may be incomplete due to SKAdNetwork (SKAN) limitations. |
#| skan_total_complete_tutorial_value | Tutorial completion value (SKAN) | Total value returned from all complete tutorial events. Data may be incomplete due to SKAdNetwork (SKAN) limitations. |
| Create group | | |
#| skan_create_group | Unique groups created (SKAN) | Number of unique create group events attributed to your ads. Data may be incomplete due to SKAdNetwork (SKAN) limitations. |
#| skan_cost_per_create_group | Cost per unique group created (SKAN) | Average cost per unique create group event. Data may be incomplete due to SKAdNetwork (SKAN) limitations. |
#| skan_create_group_rate | Unique group creation rate (SKAN) | Percentage of unique create group events out of all app install events. Data may be incomplete due to SKAdNetwork (SKAN) limitations. |
#| skan_total_create_group | Groups created (SKAN) | Number of create group events attributed to your ads. Data may be incomplete due to SKAdNetwork (SKAN) limitations. |
#| skan_cost_per_total_create_group | Cost per group created (SKAN) | Average cost per create group event. Data may be incomplete due to SKAdNetwork (SKAN) limitations. |
#| skan_total_create_group_value | Group creation value (SKAN) | Total value returned from all create group events. Data may be incomplete due to SKAdNetwork (SKAN) limitations. |
| Join group | | |
#| skan_join_group | Unique group joins (SKAN) | Number of unique join group events attributed to your ads. Data may be incomplete due to SKAdNetwork (SKAN) limitations. |
#| skan_cost_per_join_group | Cost per unique group join (SKAN) | Average cost per unique join group event. Data may be incomplete due to SKAdNetwork (SKAN) limitations. |
#| skan_join_group_rate | Unique group joining rate (SKAN) | Percentage of unique join group events out of all app install events. Data may be incomplete due to SKAdNetwork (SKAN) limitations. |
#| skan_total_join_group | Group joins (SKAN) | Number of join group events attributed to your ads. Data may be incomplete due to SKAdNetwork (SKAN) limitations. |
#| skan_cost_per_total_join_group | Cost per group join (SKAN) | Average cost per join group event. Data may be incomplete due to SKAdNetwork (SKAN) limitations. |
#| skan_total_join_group_value | Group joining value (SKAN) | Total value returned from all join group events. Data may be incomplete due to SKAdNetwork (SKAN) limitations. |
| Create role | | |
#| skan_create_gamerole | Unique roles created (SKAN) | Number of unique create role events attributed to your ads. Data may be incomplete due to SKAdNetwork (SKAN) limitations. |
#| skan_cost_per_create_gamerole | Cost per unique role created (SKAN) | Average cost per unique create role event. Data may be incomplete due to SKAdNetwork (SKAN) limitations. |
#| skan_create_gamerole_rate | Unique role creation rate (SKAN) | Percentage of unique create role events out of all app install events. Data may be incomplete due to SKAdNetwork (SKAN) limitations. |
#| skan_total_create_gamerole | Roles created (SKAN) | Number of create role events attributed to your ads. Data may be incomplete due to SKAdNetwork (SKAN) limitations. |
#| skan_cost_per_total_create_gamerole | Cost per role created (SKAN) | Average cost per create role event. Data may be incomplete due to SKAdNetwork (SKAN) limitations. |
#| skan_total_create_gamerole_value | Role creation value (SKAN) | Total value returned from all create role events. Data may be incomplete due to SKAdNetwork (SKAN) limitations. |
| Spend credit | | |
#| skan_spend_credits | Unique credit spends (SKAN) | Number of unique spend credit events attributed to your ads. Data may be incomplete due to SKAdNetwork (SKAN) limitations. |
#| skan_cost_per_spend_credits | Cost per unique credit spend (SKAN) | Average cost per unique spend credit event. Data may be incomplete due to SKAdNetwork (SKAN) limitations. |
#| skan_spend_credits_rate | Unique credit spend rate (SKAN) | Percentage of unique spend credit events out of all app install events. Data may be incomplete due to SKAdNetwork (SKAN) limitations. |
#| skan_total_spend_credits | Credit spends (SKAN) | Number of spend credit events attributed to your ads. Data may be incomplete due to SKAdNetwork (SKAN) limitations. |
#| skan_cost_per_total_spend_credits | Cost per credit spend (SKAN) | Average cost per spend credit event. Data may be incomplete due to SKAdNetwork (SKAN) limitations. |
#| skan_total_spend_credits_value | Credit spend value (SKAN) | Total value returned from all spend credit events. Data may be incomplete due to SKAdNetwork (SKAN) limitations. |
| Achieve level | | |
#| skan_achieve_level | Unique levels achieved (SKAN) | Number of unique achieve level events attributed to your ads. Data may be incomplete due to SKAdNetwork (SKAN) limitations. |
#| skan_cost_per_achieve_level | Cost per unique level achieved (SKAN) | Average cost per unique achieve level event. Data may be incomplete due to SKAdNetwork (SKAN) limitations. |
#| skan_achieve_level_rate | Unique level achievement rate (SKAN) | Percentage of unique achieve level events out of all app install events. Data may be incomplete due to SKAdNetwork (SKAN) limitations. |
#| skan_total_achieve_level | Levels achieved (SKAN) | Number of achieve level events attributed to your ads. Data may be incomplete due to SKAdNetwork (SKAN) limitations. |
#| skan_cost_per_total_achieve_level | Cost per level achieved (SKAN) | Average cost per achieve level event. Data may be incomplete due to SKAdNetwork (SKAN) limitations. |
#| skan_total_achieve_level_value | Level achievement value (SKAN) | Total value returned from all achieve level events. Data may be incomplete due to SKAdNetwork (SKAN) limitations. |
| Unlock achievement | | |
#| skan_unlock_achievement | Unique achievements unlocked (SKAN) | Number of unique unlock achievement events attributed to your ads. Data may be incomplete due to SKAdNetwork (SKAN) limitations. |
#| skan_cost_per_unlock_achievement | Cost per unique achievement unlocked (SKAN) | Average cost per unique unlock achievement event. Data may be incomplete due to SKAdNetwork (SKAN) limitations. |
#| skan_unlock_achievement_rate | Unique achievement unlocked rate (SKAN) | Percentage of unique unlock achievement events out of all app install events. Data may be incomplete due to SKAdNetwork (SKAN) limitations. |
#| skan_total_unlock_achievement | Achievements unlocked (SKAN) | Number of unlock achievement events attributed to your ads. Data may be incomplete due to SKAdNetwork (SKAN) limitations. |
#| skan_cost_per_total_unlock_achievement | Cost per achievement unlocked (SKAN) | Average cost per unlock achievement event. Data may be incomplete due to SKAdNetwork (SKAN) limitations. |
#| skan_total_unlock_achievement_value | Unlocked achievement value (SKAN) | Total value returned from all unlock achievement events. Data may be incomplete due to SKAdNetwork (SKAN) limitations. |
| Generate lead | | |
#| skan_sales_lead | Unique leads generated (SKAN) | Number of unique generate lead events attributed to your ads. Data may be incomplete due to SKAdNetwork (SKAN) limitations. |
#| skan_cost_per_sales_lead | Cost per unique lead generated (SKAN) | Average cost per unique generate lead event. Data may be incomplete due to SKAdNetwork (SKAN) limitations. |
#| skan_sales_lead_rate | Unique lead generation rate (SKAN) | Percentage of unique generate lead events out of all app install events. Data may be incomplete due to SKAdNetwork (SKAN) limitations. |
#| skan_total_sales_lead | Leads generated (SKAN) | Number of generate lead events attributed to your ads. Data may be incomplete due to SKAdNetwork (SKAN) limitations. |
#| skan_cost_per_total_sales_lead | Cost per lead generated (SKAN) | Average cost per generate lead event. Data may be incomplete due to SKAdNetwork (SKAN) limitations. |
#| skan_total_sales_lead_value | Lead generation value (SKAN) | Total value returned from all generate lead events. Data may be incomplete due to SKAdNetwork (SKAN) limitations. |
| In-app ad click | | |
#| skan_in_app_ad_click | Unique in-app ad clicks (SKAN) | Number of unique in-app ad click events attributed to your ads. Data may be incomplete due to SKAdNetwork (SKAN) limitations. |
#| skan_cost_per_in_app_ad_click | Cost per unique in-app ad click (SKAN) | Average cost per unique in-app ad click event. Data may be incomplete due to SKAdNetwork (SKAN) limitations. |
#| skan_in_app_ad_click_rate | Unique in-app ad click rate (SKAN) | Percentage of unique in-app ad click events out of all app install events. Data may be incomplete due to SKAdNetwork (SKAN) limitations. |
#| skan_total_in_app_ad_click | In-app ad clicks (SKAN) | Number of in-app ad click events attributed to your ads. Data may be incomplete due to SKAdNetwork (SKAN) limitations. |
#| skan_cost_per_total_in_app_ad_click | Cost per in-app ad click (SKAN) | Average cost per in-app ad click event. Data may be incomplete due to SKAdNetwork (SKAN) limitations. |
#| skan_total_in_app_ad_click_value | In-app ad click value (SKAN) | Total value returned from all in-app ad click events. Data may be incomplete due to SKAdNetwork (SKAN) limitations. |
| In-app ad impression | | |
#| skan_in_app_ad_impr | Unique in-app ad impressions (SKAN) | Number of unique in-app ad impression events attributed to your ads. Data may be incomplete due to SKAdNetwork (SKAN) limitations. |
#| skan_cost_per_in_app_ad_impr | Cost per unique in-app ad impression (SKAN) | Average cost per unique in-app ad impression event. Data may be incomplete due to SKAdNetwork (SKAN) limitations. |
#| skan_in_app_ad_impr_rate | Unique in-app ad impression rate (SKAN) | Percentage of unique in-app ad impression events out of all app install events. Data may be incomplete due to SKAdNetwork (SKAN) limitations. |
#| skan_total_in_app_ad_impr | In-app ad impressions (SKAN) | Number of in-app ad impression events attributed to your ads. Data may be incomplete due to SKAdNetwork (SKAN) limitations. |
#| skan_cost_per_total_in_app_ad_impr | Cost per in-app ad impression (SKAN) | Average cost per in-app ad impression event. Data may be incomplete due to SKAdNetwork (SKAN) limitations. |
#| skan_total_in_app_ad_impr_value | In-app ad impression value (SKAN) | Total value returned from all in-app ad impression events. Data may be incomplete due to SKAdNetwork (SKAN) limitations. |
| Loan application | | |
#| skan_loan_apply | Unique loan approvals (SKAN) | Number of unique loan approval events attributed to your ads. Data may be incomplete due to SKAdNetwork (SKAN) limitations. |
#| skan_cost_per_loan_apply | Cost per unique loan approval (SKAN) | Average cost per unique loan approval event. Data may be incomplete due to SKAdNetwork (SKAN) limitations. |
#| skan_loan_apply_rate | Unique loan approval rate (SKAN) | Percentage of unique loan approval events out of all app install events. Data may be incomplete due to SKAdNetwork (SKAN) limitations. |
#| skan_total_loan_apply | Loan approvals (SKAN) | Number of loan approval events attributed to your ads. Data may be incomplete due to SKAdNetwork (SKAN) limitations. |
#| skan_cost_per_total_loan_apply | Cost per loan approval (SKAN) | Average cost per loan approval event. Data may be incomplete due to SKAdNetwork (SKAN) limitations. |
| Loan approval | | |
#| skan_loan_credit | Unique loan approvals (SKAN) | Number of unique loan approval events attributed to your ads. Data may be incomplete due to SKAdNetwork (SKAN) limitations. |
#| skan_cost_per_loan_credit | Cost per unique loan approval (SKAN) | Average cost per unique loan approval event. Data may be incomplete due to SKAdNetwork (SKAN) limitations. |
#| skan_loan_credit_rate | Unique loan approval rate (SKAN) | Percentage of unique loan approval events out of all app install events. Data may be incomplete due to SKAdNetwork (SKAN) limitations. |
#| skan_total_loan_credit | Loan approvals (SKAN) | Number of loan approval events attributed to your ads. Data may be incomplete due to SKAdNetwork (SKAN) limitations. |
#| skan_cost_per_total_loan_credit | Cost per loan approval (SKAN) | Average cost per loan approval event. Data may be incomplete due to SKAdNetwork (SKAN) limitations. |
| Loan disbursal | |
#| skan_loan_disbursement | Unique loan disbursals (SKAN) | Number of unique loan disbursal events attributed to your ads. Data may be incomplete due to SKAdNetwork (SKAN) limitations. |
#| skan_cost_per_loan_disbursement | Cost per unique loan disbursal (SKAN) | Average cost per unique loan disbursal event. Data may be incomplete due to SKAdNetwork (SKAN) limitations. |
#| skan_loan_disbursement_rate | Unique loan disbursal rate (SKAN) | Percentage of unique loan disbursal events out of all app install events. Data may be incomplete due to SKAdNetwork (SKAN) limitations. |
#| skan_total_loan_disbursement | Loan disbursals (SKAN) | Number of loan disbursal events attributed to your ads. Data may be incomplete due to SKAdNetwork (SKAN) limitations. |
#| skan_cost_per_total_loan_disbursement | Cost per loan disbursal (SKAN) | Average cost per loan disbursal event. Data may be incomplete due to SKAdNetwork (SKAN) limitations. |
| Login | | |
#| skan_login | Unique logins (SKAN) | Number of unique login events attributed to your ads. Data may be incomplete due to SKAdNetwork (SKAN) limitations. |
#| skan_cost_per_login | Cost per unique login (SKAN) | Average cost per unique login event. Data may be incomplete due to SKAdNetwork (SKAN) limitations. |
#| skan_login_rate | Unique login rate (SKAN) | Percentage of unique login events out of all app install events. Data may be incomplete due to SKAdNetwork (SKAN) limitations. |
#| skan_total_login | Logins (SKAN) | Number of login events attributed to your ads. Data may be incomplete due to SKAdNetwork (SKAN) limitations. |
#| skan_cost_per_total_login | Cost per login (SKAN) | Average cost per login event. Data may be incomplete due to SKAdNetwork (SKAN) limitations. |
| Rate | | |
#| skan_ratings | Unique ratings (SKAN) | Number of unique rate events attributed to your ads. Data may be incomplete due to SKAdNetwork (SKAN) limitations. |
#| skan_cost_per_ratings | Cost per unique rating (SKAN) | Average cost per unique rate event. Data may be incomplete due to SKAdNetwork (SKAN) limitations. |
#| skan_ratings_rate | Unique rate rate (SKAN) | Percentage of unique rate events out of all app install events. Data may be incomplete due to SKAdNetwork (SKAN) limitations. |
#| skan_total_ratings | Ratings (SKAN) | Number of rate events attributed to your ads. Data may be incomplete due to SKAdNetwork (SKAN) limitations. |
#| skan_cost_per_total_ratings | Cost per rating (SKAN) | Average cost per rate event. Data may be incomplete due to SKAdNetwork (SKAN) limitations. |
#| skan_total_ratings_value | Rating value (SKAN) | Total value returned from all rate events. Data may be incomplete due to SKAdNetwork (SKAN) limitations. |
| Search | | |
#| skan_search | Unique searches (SKAN) | Number of unique search events attributed to your ads. Data may be incomplete due to SKAdNetwork (SKAN) limitations. |
#| skan_cost_per_search | Cost per unique search (SKAN) | Average cost per unique search event. Data may be incomplete due to SKAdNetwork (SKAN) limitations. |
#| skan_search_rate | Unique search rate (SKAN) | Percentage of unique search events out of all app install events. Data may be incomplete due to SKAdNetwork (SKAN) limitations. |
#| skan_total_search | Searches (SKAN) | Number of search events attributed to your ads. Data may be incomplete due to SKAdNetwork (SKAN) limitations. |
#| skan_cost_per_total_search | Cost per search (SKAN) | Average cost per search event. Data may be incomplete due to SKAdNetwork (SKAN) limitations. |
| Start trial | | |
#| skan_start_trial | Unique trial started (SKAN) | Number of unique start trial events attributed to your ads. Data may be incomplete due to SKAdNetwork (SKAN) limitations. |
#| skan_cost_per_start_trial | Cost per unique trial started (SKAN) | Average cost per unique start trial event. Data may be incomplete due to SKAdNetwork (SKAN) limitations. |
#| skan_start_trial_rate | Unique trial start rate (SKAN) | Percentage of unique start trial events out of all app install events. Data may be incomplete due to SKAdNetwork (SKAN) limitations. |
#| skan_total_start_trial | Trials started (SKAN) | Number of start trial events attributed to your ads. Data may be incomplete due to SKAdNetwork (SKAN) limitations. |
#| skan_cost_per_total_start_trial | Cost per trial started (SKAN) | Average cost per start trial event. Data may be incomplete due to SKAdNetwork (SKAN) limitations. |
| Subscribe | | |
#| skan_subscribe | Unique subscriptions (SKAN) | Number of unique subscribe events attributed to your ads. Data may be incomplete due to SKAdNetwork (SKAN) limitations. |
#| skan_cost_per_subscribe | Cost per unique subscription (SKAN) | Average cost per unique subscribe event. Data may be incomplete due to SKAdNetwork (SKAN) limitations. |
#| skan_subscribe_rate | Unique subscription rate (SKAN) | Percentage of unique subscribe events out of all app install events. Data may be incomplete due to SKAdNetwork (SKAN) limitations. |
#| skan_total_subscribe | Subscriptions (SKAN) | Number of subscribe events attributed to your ads. Data may be incomplete due to SKAdNetwork (SKAN) limitations. |
#| skan_cost_per_total_subscribe | Cost per subscription (SKAN) | Average cost per subscribe event. Data may be incomplete due to SKAdNetwork (SKAN) limitations. |
#| skan_total_subscribe_value | Subscription value (SKAN) | Total value returned from all subscribe events. Data may be incomplete due to SKAdNetwork (SKAN) limitations. |
```

## Attribution metrics (SKAN)
Attribution metrics measure events attributed to ad impressions.

```xtable
| Field {30%}| Description {25%} | Details{45%} |
|---|---|---|
| skan_vta_conversion | VTA conversions (SKAN) | Number of conversion events attributed to ad impressions. Data may be incomplete due to SKAdNetwork (SKAN) limitations. |
| skan_cost_per_vta_conversion | Cost per VTA conversion (SKAN) | Average cost per conversion event attributed to an ad impression. Data may be incomplete due to SKAdNetwork (SKAN) limitations. |
| skan_vta_app_install | VTA app installs (SKAN) | Number of app install events attributed to ad impressions. Data may be incomplete due to SKAdNetwork (SKAN) limitations. |
| skan_cost_per_vta_app_install | Cost per VTA app install (SKAN) | Average cost per app install event attributed to an ad impression. Data may be incomplete due to SKAdNetwork (SKAN) limitations. |
| skan_vta_registration | VTA registrations (SKAN) | Number of in-app registration events attributed to an ad impression. Data may be incomplete due to SKAdNetwork (SKAN) limitations. |
| skan_cost_per_vta_registration | Cost per VTA registration (SKAN) | Average cost per in-app registration event attributed to an ad impression. Data may be incomplete due to SKAdNetwork (SKAN) limitations. |
| skan_vta_purchase | VTA purchases (SKAN) | Number of in-app purchase events attributed to ad impressions. Data may be incomplete due to SKAdNetwork (SKAN) limitations. |
| skan_cost_per_vta_purchase | Cost per VTA purchase (SKAN) | Average cost per in-app purchase event attributed to an ad impression. Data may be incomplete due to SKAdNetwork (SKAN) limitations. |
| skan_cta_conversion | CTA conversions (SKAN) | Number of in-app conversion events attributed to ad impressions. Data may be incomplete due to SKAdNetwork (SKAN) limitations. |
| skan_cost_per_cta_conversion | Cost per CTA conversion (SKAN) | Average cost per in-app conversion event attributed to a click on your ad. Data may be incomplete due to SKAdNetwork (SKAN) limitations. |
| skan_cta_app_install | CTA app installs (SKAN) | Number of app install events attributed to clicks on your ad. Data may be incomplete due to SKAdNetwork (SKAN) limitations. |
| skan_cost_per_cta_app_install | Cost per CTA app install (SKAN) | Average cost per app install event attributed to a click on your ad. Data may be incomplete due to SKAdNetwork (SKAN) limitations. |
| skan_cta_registration | CTA registrations (SKAN) | Number of in-app registration events attributed to a click on your ad. Data may be incomplete due to SKAdNetwork (SKAN) limitations. |
| skan_cost_per_cta_registration | Cost per CTA registration (SKAN) | Average cost per in-app registration event attributed to a click on your ad. Data may be incomplete due to SKAdNetwork (SKAN) limitations. |
| skan_cta_purchase | CTA purchases (SKAN) | Number of in-app purchase events attributed to clicks on your ad. Data may be incomplete due to SKAdNetwork (SKAN) limitations. |
| skan_cost_per_cta_purchase | Cost per CTA purchase (SKAN) | Average cost per in-app purchase event attributed to a click on your ad. Data may be incomplete due to SKAdNetwork (SKAN) limitations. |
```

# SAN metrics
[Self Attributing Network (SAN)](https://ads.tiktok.com/help/article/about-self-attribution-transition) metrics are data for [Advanced Dedicated Campaigns](https://business-api.tiktok.com/portal/docs?id=1797011827608577). Learn more about [Dedicated Campaign quota](https://business-api.tiktok.com/portal/docs?id=1740029173531649#item-link-Dedicated%20Campaign%20quota).

To determine whether a Dedicated Campaign is an Advanced Dedicated Campaign, use [/campaign/get/](https://business-api.tiktok.com/portal/docs?id=1739315828649986) and check whether the returned `is_advanced_dedicated_campaign` is `true`.

```xtable
| Field {32%}| Type{8%}| Description{22%}| Detail{38%}|
|---|---|---|---|
| real_time_app_install | string | App installs by conversion time| The number of times your mobile app was installed that were recorded as app events and attributed to your ads. |
| registration | string | Unique registrations (app) | The number of unique app registration actions attributed to your ads. |
| total_registration | string | Registrations (app) | The number of app registration actions attributed to your ads. |
| purchase | string | Unique purchases (app) | The number of unique app purchase actions attributed to your ads. |
| total_purchase | string | Purchases (app) | The number of app purchase actions attributed to your ads. |
| total_purchase_value | string | Purchase value (app) | The total value of app purchase actions attributed to your ads. |
| app_event_add_to_cart | string | Unique adds to cart (app) | The number of unique app add to cart actions attributed to your ads. |
| total_app_event_add_to_cart | string | Adds to cart (app) | The number of app add to cart actions attributed to your ads. |
| total_app_event_add_to_cart_value | string | Add to cart value (app) | The total value of app add to cart actions attributed to your ads. |
| checkout | string | Unique checkouts (app) | The number of unique app checkout actions attributed to your ads. |
| total_checkout | string | Checkouts (app) | The number of app checkout actions attributed to your ads. |
| total_checkout_value | string | Checkout value (app) | The total value of app checkout actions attributed to your ads. |
| view_content | string | Unique content views (app) | The number of unique app view content actions attributed to your ads. |
| total_view_content | string | Content views (app) | The number of app view content actions attributed to your ads. |
| total_view_content_value | string | Content view value (app) | The total value of app view content actions attributed to your ads. |
| next_day_open | string | Day 1 retention | The number of unique day 2 retention events that are attributed to your ads. |
| total_next_day_open | string | Total day 1 retention | The number of day 2 retention events that are attributed to your ads. |
| day7_retention | string | Day 7 retentions | Number of Day 7 retentions from your mobile app counted as app events and attributed to your ads. |
| total_day7_retention | string | Day 7 retentions | Total number of Day 7 retentions from your mobile app counted as app events and attributed to your ads. |
| total_day7_retention_value | string | Day 7 retention value | Total value returned from all Day 7 retentions. |
| launch_app | string | Unique app launches (app) | The number of unique launch app actions attributed to your ads. |
| total_launch_app | string | App launches (app) | The number of launch app actions attributed to your ads. |
| complete_tutorial | string | Unique tutorials completed (app) | The number of unique app complete tutorial actions attributed to your ads. |
| total_complete_tutorial | string | Tutorials completed (app) | The number of app complete tutorial actions attributed to your ads. |
| total_complete_tutorial_value | string | Tutorial completion value (app) | The total value of app complete tutorial actions attributed to your ads. |
| create_group | string | Unique groups created (app) | The number of unique app create group actions attributed to your ads. |
| total_create_group | string | Groups created (app) | The number of app create group actions attributed to your ads. |
| total_create_group_value | string | Group creation value (app) | The total value of app create group actions attributed to your ads. |
| join_group | string | Unique group joins (app) | The number of unique app join group actions attributed to your ads. |
| total_join_group | string | Group joins (app) | The number of app join group actions attributed to your ads. |
| total_join_group_value | string | Group joining value (app) | The total value of app join group actions attributed to your ads. |
| create_gamerole | string | Unique roles created (app) | The number of unique app create role actions attributed to your ads. |
| total_create_gamerole | string | Roles created (app) | The number of app create role actions attributed to your ads. |
| total_create_gamerole_value | string | Role creation value (app) | The total value of app create role actions attributed to your ads. |
| spend_credits | string | Unique credit spends (app) | The number of unique app spend credit actions attributed to your ads. |
| total_spend_credits | string | Credit spends (app) | The number of app spend credit actions attributed to your ads. |
| total_spend_credits_value | string | Credit spend value (app) | The total value of app spend credit actions attributed to your ads. |
| achieve_level | string | Unique levels achieved (app) | The number of unique app achieve level actions attributed to your ads. |
| total_achieve_level | string | Levels achieved (app) | The number of app achieve level actions attributed to your ads. |
| total_achieve_level_value | string | Level achievement value (app) | The total value of app achieve level actions attributed to your ads. |
| unlock_achievement | string | Unique achievements unlocked (app) | The number of unique app unlock achievement actions attributed to your ads. |
| total_unlock_achievement | string | Achievements unlocked (app) | The number of app unlock achievement actions attributed to your ads. |
| total_unlock_achievement_value | string | Unlocked achievement value (app) | The total value of app unlock achievement actions attributed to your ads. |
| sales_lead | string | Unique leads generated (app) | The number of unique app generate lead actions attributed to your ads. |
| total_sales_lead | string | Leads generated (app) | The number of app generate lead actions attributed to your ads. |
| total_sales_lead_value | string | Lead generation value (app) | The total value of app generate lead actions attributed to your ads. |
| in_app_ad_click | string | Unique in-app ad clicks (app) | The number of unique in-app ad clicks attributed to your ads. |
| total_in_app_ad_click | string | In-app ad clicks (app) | The number of in-app ad clicks attributed to your ads. |
| total_in_app_ad_click_value | string | In-app ad click value (app) | The total value of in-app ad clicks attributed to your ads. |
| in_app_ad_impr | string | Unique in-app ad impressions (app) | The number of unique in-app ad impressions attributed to your ads. |
| total_in_app_ad_impr | string | In-app ad impressions (app) | The number of in-app ad impressions attributed to your ads. |
| total_in_app_ad_impr_value | string | In-app ad impression value (app) | The total value of in-app ad impressions attributed to your ads. |
| loan_apply | string | Unique loan applications (app) | The number of unique app loan application actions attributed to your ads. |
| total_loan_apply | string | Loan applications (app) | The number of app loan application actions attributed to your ads. |
| loan_credit | string | Unique loan approvals (app) | The number of unique app loan approval actions attributed to your ads. |
| total_loan_credit | string | Loan approvals (app) | The number of app loan approval actions attributed to your ads. |
| loan_disbursement | string | Unique loan disbursals (app) | The number of unique app loan disbursal actions attributed to your ads. |
| total_loan_disbursement | string | Loan disbursals (app) | The number of app loan disbursal actions attributed to your ads. |
| login | string | Unique logins (app) | The number of unique app login actions attributed to your ads. |
| total_login | string | Logins (app) | The number of app login actions attributed to your ads. |
| ratings | string | Unique ratings (app) | The number of unique app rate actions attributed to your ads. |
| total_ratings | string | Ratings (app) | The number of app rate actions attributed to your ads. |
| total_ratings_value | string | Rating value (app) | The total value of app rate actions attributed to your ads. |
| search | string | Unique searches (app) | The number of unique app search actions attributed to your ads. |
| total_search | string | Searches (app) | The number of app search actions attributed to your ads. |
| start_trial | string | Unique trial started (app) | The number of unique app start trial actions attributed to your ads. |
| total_start_trial | string | Trials started (app) | The number of app start trial actions attributed to your ads. |
| subscribe | string | Unique subscriptions (app) | The number of unique app subscribe actions attributed to your ads. |
| total_subscribe | string | Subscriptions (app) | The number of app subscribe actions attributed to your ads. |
| total_subscribe_value | string | Subscription value (app) | The total value of app subscribe actions attributed to your ads. |
| unique_custom_app_events | string | Unique custom events (App) | The number of unique custom app events attributed to your ads. |
| custom_app_events | string | Custom events (App) | The number of custom app events attributed to your ads. |
| custom_app_events_value | string | Custom event value (App) | The total value of custom app events attributed to your ads. |
| unique_ad_impression_events | string | Unique ad impressions | The number of unique ad impression events from your mobile app counted as app events and attributed to your ads. |
| ads_impression_events | string | Ads impressions | The total number of ad impression events from your mobile app counted as app events and attributed to your ads. |
| total_ad_impression_events_value | string | Ads impression value | The total value returned from all ad impression events. |
```
