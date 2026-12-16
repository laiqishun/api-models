---
title: TikTok for Business Reporting API
description: "Synchronous & asynchronous integrated reports, GMV Max Campaign reports, Upgraded Smart+ reports, Ad Insight, Creative Fatigue Insight, and MMM data reports."
---

# TikTok for Business Reporting API

Synchronous & asynchronous integrated reports, GMV Max Campaign reports, Upgraded Smart+ reports, Ad Insight, Creative Fatigue Insight, and MMM data reports. (16 operations, Marketing API `v1.3`, base URL `https://business-api.tiktok.com/open_api/v1.3`).

## API List

- [(To be deprecated) Run a Legacy Smart+ Campaign report](operations/campaign-spc-report-get.json) (GET /campaign/spc/report/get/)：Run a Smart+ Campaign report. *(Permission: `Reporting > Consolidated Report`)*
- [Get Creative Fatigue Detection results](operations/creative-fatigue-get.json) (GET /creative_fatigue/get/)：Use this endpoint to detect whether Creative Fatigue occurred for an ad within a specified time range in the past. *(Permission: `Reporting > Creative Fatigue Insight`)*
- [Run a GMV Max Campaign report](operations/gmv-max-report-get.json) (GET /gmv_max/report/get/)：Run a GMV Max Campaign report. *(Permission: `Reporting > GMV MAX Report`)*
- [Check the status of an MMM data request](operations/mmm-api-check.json) (GET /mmm/api/check/)：Check the status of an MMM data request. *(Permission: `Reporting > MMM Data Report`)*
- [Create an MMM data request](operations/mmm-api-create.json) (POST /mmm/api/create/)：Create an MMM data request. *(Permission: `Reporting > MMM Data Report`)*
- [Obtain the download URL for MMM data](operations/mmm-api-download.json) (GET /mmm/api/download/)：Obtain the download URL for MMM data. *(Permission: `Reporting > MMM Data Report`)*
- [Get the MMM data request history](operations/mmm-api-history.json) (GET /mmm/api/history/)：Get the MMM data request history. *(Permission: `Reporting > MMM Data Report`)*
- [Get ad benchmarks](operations/report-ad-benchmark-get.json) (GET /report/ad_benchmark/get/)：Use this endpoint to get benchmarks about the performance of an ad. *(Permission: `Reporting > Ad Insight Report`)*
- [Run a synchronous report](operations/report-integrated-get.json) (GET /report/integrated/get/)：Run an integrated report to get data about ad spend and performance, audience data, playable ads, or DSA. This is a `GET` request to get synchronous reporting data only. *(Permission: `Reporting > Consolidated Report`)*
- [Cancel an asynchronous report task](operations/report-task-cancel.json) (POST /report/task/cancel/)：Cancel an asynchronous report task *(Permission: `Reporting > Consolidated Report`)*
- [Get the status of an async report task](operations/report-task-check.json) (GET /report/task/check/)：Check the status of an asynchronous report task. *(Permission: `Reporting > Consolidated Report`)*
- [Create an asynchronous report task](operations/report-task-create.json) (POST /report/task/create/)：Create a standard (synchronous) report and an asynchrounous report. *(Permission: `Reporting > Consolidated Report`)*
- [Download the output of an async report task](operations/report-task-download.json) (GET /report/task/download/)：Download the data of an asynchronous report. *(Permission: `Reporting > Consolidated Report`)*
- [Get in-second performance](operations/report-video-performance-get.json) (GET /report/video_performance/get/)：Get in-second performance data about a video. *(Permission: `Reporting > Ad Insight Report`)*
- [Run an Upgraded Smart+ Creative Breakdown Report](operations/smart-plus-material-report-breakdown.json) (GET /smart_plus/material_report/breakdown/)：Run an Upgraded Smart+ Creative Breakdown Report. *(Permission: `Reporting > Upgraded Smart+ Report`)*
- [Run an Upgraded Smart+ Creative Overview Report](operations/smart-plus-material-report-overview.json) (GET /smart_plus/material_report/overview/)：Run an Upgraded Smart+ Creative Overview Report. *(Permission: `Reporting > Upgraded Smart+ Report`)*
