---
title: TikTok for Business Pixel Management API
description: "TikTok Pixel creation, updates, reading, events configuration, and pixel-level reporting."
---

# TikTok for Business Pixel Management API

TikTok Pixel creation, updates, reading, events configuration, and pixel-level reporting. (8 operations, Marketing API `v1.3`, base URL `https://business-api.tiktok.com/open_api/v1.3`).

## API List

- [Create a pixel](operations/pixel-create.json) (POST /pixel/create/)：Create a Pixel. *(Permission: `Pixel Management > Create and Update Pixels`)*
- [Create Pixel Events](operations/pixel-event-create.json) (POST /pixel/event/create/)：Choose either an industry or custom template to define your events. *(Permission: `Pixel Management > Create and Update Pixels`)*
- [Delete a Pixel Event](operations/pixel-event-delete.json) (POST /pixel/event/delete/)：Delete Pixel events. *(Permission: `Pixel Management > Create and Update Pixels`)*
- [Get Pixel Event statistics](operations/pixel-event-stats.json) (GET /pixel/event/stats/)：View statistics of an event data over a period of time. *(Permission: `Pixel Management > Pixel Level Reporting`)*
- [Update a Pixel Event](operations/pixel-event-update.json) (POST /pixel/event/update/)：Update the name of a Pixel event and the conversion value. *(Permission: `Pixel Management > Create and Update Pixels`)*
- [Get Instant Page events](operations/pixel-instant-page-event.json) (GET /pixel/instant_page/event/)：Get the supported events for Instant Pages based on your objective types and optimization goals. *(Permission: `Pixel Management > Create and Update Pixels`)*
- [Get pixels](operations/pixel-list.json) (GET /pixel/list/)：Obtain a list of Pixel information. *(Permission: `Pixel Management > Read Pixels`)*
- [Update a pixel](operations/pixel-update.json) (POST /pixel/update/)：Update a Pixel. *(Permission: `Pixel Management > Create and Update Pixels`)*
