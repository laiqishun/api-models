---
title: TikTok for Business DPA Catalog Management API
description: "Dynamic Product Ads catalogs, products, feeds, product sets, catalog videos, templates, event source bindings, insights, and diagnostics."
---

# TikTok for Business DPA Catalog Management API

Dynamic Product Ads catalogs, products, feeds, product sets, catalog videos, templates, event source bindings, insights, and diagnostics. (48 operations, Marketing API `v1.3`, base URL `https://business-api.tiktok.com/open_api/v1.3`).

## API List

- [Get available regions](operations/catalog-available-country-get.json) (GET /catalog/available_country/get/)：the countries and regions that ads for a catalog can be delivered to. *(Permission: `DPA Catalog Management > Catalog Management > Read Catalogs`)*
- [Migrate a catalog to a BC](operations/catalog-capitalize.json) (POST /catalog/capitalize/)：If your catalogs are still under your ad account, use this endpoint to migrate them to your Business Center. *(Permission: `DPA Catalog Management > Catalog Management > Create and Update Catalogs`)*
- [Create a catalog](operations/catalog-create.json) (POST /catalog/create/)：Create a catalog by specifying information such as name, targeted locations, and currency. *(Permission: `DPA Catalog Management > Catalog Management > Create and Update Catalogs`)*
- [Delete a catalog](operations/catalog-delete.json) (POST /catalog/delete/)：Delete a catalog. *(Permission: `DPA Catalog Management > Catalog Management > Create and Update Catalogs`)*
- [Bind an event source to a catalog](operations/catalog-eventsource-bind.json) (POST /catalog/eventsource/bind/)：Bind app or website event sources to a catalog in a Business Center. *(Permission: `DPA Catalog Management > Event Source Bind > Create and Delete Event Source Bind`)*
- [Unbind an event source from a catalog](operations/catalog-eventsource-unbind.json) (POST /catalog/eventsource/unbind/)：Unbind event sources from a catalog. *(Permission: `DPA Catalog Management > Event Source Bind > Create and Delete Event Source Bind`)*
- [Get event source binding info of a catalog](operations/catalog-eventsource-bind-get.json) (GET /catalog/eventsource_bind/get/)：Get event source binding information. *(Permission: `DPA Catalog Management > Event Source Bind > Read Event Source Bind`)*
- [Create a feed](operations/catalog-feed-create.json) (POST /catalog/feed/create/)：Create a feed. *(Permission: `DPA Catalog Management > Feed > Post Feed`)*
- [Delete a feed](operations/catalog-feed-delete.json) (POST /catalog/feed/delete/)：Delete a feed. *(Permission: `DPA Catalog Management > Feed > Post Feed`)*
- [Get feeds](operations/catalog-feed-get.json) (GET /catalog/feed/get/)：Get all feeds or a particular feed. *(Permission: `DPA Catalog Management > Feed > Get Feed`)*
- [Get the log of a feed](operations/catalog-feed-log.json) (GET /catalog/feed/log/)：Get the last 10 operations of a feed. *(Permission: `DPA Catalog Management > Feed > Get Feed`)*
- [Update the schedule status of a feed](operations/catalog-feed-switch.json) (POST /catalog/feed/switch/)：Update the schedule status of a feed *(Permission: `DPA Catalog Management > Feed > Post Feed`)*
- [Update a feed](operations/catalog-feed-update.json) (POST /catalog/feed/update/)：Update a feed. *(Permission: `DPA Catalog Management > Feed > Post Feed`)*
- [Get catalogs](operations/catalog-get.json) (GET /catalog/get/)：Get all catalogs or a particular catalog. *(Permission: `DPA Catalog Management > Catalog Management > Read Catalogs`)*
- [Get trending catalog product categories](operations/catalog-insight-category-get.json) (GET /catalog/insight/category/get/)：Get trending catalog product categories. *(Permission: `DPA Catalog Management > Catalog Insight > Catalog Insight`)*
- [Get filters for catalog product insights](operations/catalog-insight-filter-get.json) (GET /catalog/insight/filter/get/)：Get filters for catalog product insights. *(Permission: `DPA Catalog Management > Catalog Insight > Catalog Insight`)*
- [Get trending catalog products](operations/catalog-insight-product-get.json) (GET /catalog/insight/product/get/)：Get trending catalog products. *(Permission: `DPA Catalog Management > Catalog Insight > Catalog Insight`)*
- [Get the lexicon list for a catalog](operations/catalog-lexicon-get.json) (GET /catalog/lexicon/get/)：Get the lexicon for your catalog. A lexicon means a list of variables that you can use in ad texts when promoting your catalog. *(Permission: `DPA Catalog Management > Catalog Management > Read Catalogs`)*
- [Get locations and currencies](operations/catalog-location-currency-get.json) (GET /catalog/location_currency/get/)：Get the list of locations (country or region abbreviations) that are supported by Catalog API and the corresponding currencies for each location. *(Permission: `DPA Catalog Management > Catalog Management > Read Catalogs`)*
- [Get the overview of a catalog](operations/catalog-overview.json) (GET /catalog/overview/)：You can get the number of products in different audit status (approved, rejected, and processing) in a catalog. *(Permission: `DPA Catalog Management > Catalog Management > Read Catalogs`)*
- [Remove products](operations/catalog-product-delete.json) (POST /catalog/product/delete/)：Delete products in bulk. *(Permission: `DPA Catalog Management > Product Management > Create and Update Product`)*
- [Upload products via a file URL](operations/catalog-product-file.json) (POST /catalog/product/file/)：Upload products via file URL. *(Permission: `DPA Catalog Management > Product Management > Create and Update Product`)*
- [Get products](operations/catalog-product-get.json) (GET /catalog/product/get/)：Get a list of products in your product catalog. *(Permission: `DPA Catalog Management > Product Management > Read Products`)*
- [Get the product handling log](operations/catalog-product-log.json) (GET /catalog/product/log/)：Use this endpoint to find out  if a product was uploaded or deleted successfully, and what to do if it failed. *(Permission: `DPA Catalog Management > Product Management > Read Products`)*
- [Update products](operations/catalog-product-update.json) (POST /catalog/product/update/)：Update products in bulk. *(Permission: `DPA Catalog Management > Product Management > Create and Update Product`)*
- [Upload products via a JSON schema](operations/catalog-product-upload.json) (POST /catalog/product/upload/)：Upload products. *(Permission: `DPA Catalog Management > Product Management > Create and Update Product`)*
- [Create a product set by conditions](operations/catalog-set-create.json) (POST /catalog/set/create/)：Create a product set by conditions. *(Permission: `DPA Catalog Management > DPA Set Management > Post Catalog Set`)*
- [Delete product sets](operations/catalog-set-delete.json) (POST /catalog/set/delete/)：Delete product sets. *(Permission: `DPA Catalog Management > DPA Set Management > Post Catalog Set`)*
- [Get product sets](operations/catalog-set-get.json) (GET /catalog/set/get/)：Get product sets. *(Permission: `DPA Catalog Management > Get Catalog Set`)*
- [Get products in a product set](operations/catalog-set-product-get.json) (GET /catalog/set/product/get/)：Get products in a product set. *(Permission: `DPA Catalog Management > DPA Set Management > Get Catalog Set`)*
- [Update a product set](operations/catalog-set-update.json) (POST /catalog/set/update/)：Update a product set. *(Permission: `DPA Catalog Management > DPA Set Management > Post Catalog Set`)*
- [Create a product set by file](operations/catalog-set-upload.json) (POST /catalog/set/upload/)：Create a product set by file. *(Permission: `DPA Catalog Management > DPA Set Management > Post Catalog Set`)*
- [Upload video template](operations/catalog-template-upload.json) (POST /catalog/template/upload/)：Upload a custom video template to Business Center and associate it with a group of catalogs. *(Permission: `DPA Catalog Management > Template > Template`)*
- [Preview video template](operations/catalog-template-preview-create.json) (POST /catalog/template_preview/create/)：Preview a video template. *(Permission: `DPA Catalog Management > Template > Template`)*
- [Update the name of a catalog](operations/catalog-update.json) (POST /catalog/update/)：Use this endpoint to update the name of a catalog. The catalog must be under a Business Center. *(Permission: `DPA Catalog Management > Catalog Management > Create and Update Catalogs`)*
- [Delete uploaded catalog videos](operations/catalog-video-delete.json) (POST /catalog/video/delete/)：Delete uploaded catalog videos. *(Permission: `DPA Catalog Management > Catalog Video Management > Post Catalog Video`)*
- [Upload catalog videos via a file URL](operations/catalog-video-file.json) (POST /catalog/video/file/)：Upload catalog videos via a file URL. *(Permission: `DPA Catalog Management > Catalog Video Management > Post Catalog Video`)*
- [Get the uploaded catalog videos within a catalog](operations/catalog-video-get.json) (GET /catalog/video/get/)：Get the uploaded catalog videos within a catalog. *(Permission: `DPA Catalog Management > Catalog Video Management > Get Catalog Video`)*
- [Get the catalog video handling log](operations/catalog-video-log.json) (GET /catalog/video/log/)：Get the catalog video handling log. *(Permission: `DPA Catalog Management > Catalog Video Management > Get Catalog Video`)*
- [(Deprecated) Create a video package](operations/catalog-video-package-create.json) (POST /catalog/video_package/create/)：Create video package. *(Permission: `DPA Catalog Management > Catalog Video Management > Post Catalog Video`)*
- [(Deprecated) Delete a video package](operations/catalog-video-package-delete.json) (POST /catalog/video_package/delete/)：Delete video package. *(Permission: `DPA Catalog Management > Catalog Video Management > Post Catalog Video`)*
- [Get video packages](operations/catalog-video-package-get.json) (GET /catalog/video_package/get/)：Get video packages. *(Permission: `DPA Catalog Management > Catalog Video Management > Get Catalog Video`)*
- [(Deprecated) Update the name of a video package](operations/catalog-video-package-update.json) (POST /catalog/video_package/update/)：Update video package. *(Permission: `DPA Catalog Management > Catalog Video Management > Post Catalog Video`)*
- [Get synchronous catalog product diagnostic information](operations/diagnostic-catalog.json) (GET /diagnostic/catalog/)：Get synchronous catalog product diagnostic information. *(Permission: `DPA Catalog Management > Diagnostic > Diagnostic`)*
- [Get catalog event source diagnostic information](operations/diagnostic-catalog-eventsource-issue.json) (GET /diagnostic/catalog/eventsource/issue/)：Get catalog event source diagnostic information. *(Permission: `DPA Catalog Management > Event Source Bind > Read Event Source Bind`)*
- [Get catalog event trends and match rate](operations/diagnostic-catalog-eventsource-metric.json) (GET /diagnostic/catalog/eventsource/metric/)：Get catalog event trends and match rate. *(Permission: `DPA Catalog Management > Event Source Bind > Read Event Source Bind`)*
- [Create an asynchronous download task for catalog product diagnostic information](operations/diagnostic-catalog-product-task-create.json) (POST /diagnostic/catalog/product/task/create/)：Create an asynchronous download task for catalog product diagnostic information. *(Permission: `DPA Catalog Management > Diagnostic > Diagnostic`)*
- [Download asynchronous catalog product diagnostic information](operations/diagnostic-catalog-product-task-get.json) (GET /diagnostic/catalog/product/task/get/)：Download asynchronous catalog product diagnostic information. *(Permission: `DPA Catalog Management > Diagnostic > Diagnostic`)*
