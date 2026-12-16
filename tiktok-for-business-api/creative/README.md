---
title: TikTok for Business Creative Management API
description: "Ad videos, images, chunked uploads, TikTok posts & Spark Ads identities, creative tools, discovery, dynamic scenes, recommendations, Smart Fix, playable ads, instant pages, and music."
---

# TikTok for Business Creative Management API

Ad videos, images, chunked uploads, TikTok posts & Spark Ads identities, creative tools, discovery, dynamic scenes, recommendations, Smart Fix, playable ads, instant pages, and music. (73 operations, Marketing API `v1.3`, base URL `https://business-api.tiktok.com/open_api/v1.3`).

## API List

- [Preview an ad or a creative](operations/creative-ads-preview-create.json) (POST /creative/ads_preview/create/)：Preview an ad or a creative. *(Permission: `Creative Management > Creative tool`)*
- [Delete creative assets](operations/creative-asset-delete.json) (POST /creative/asset/delete/)：Delete creative assets. *(Permission: `Creative Management > Creative tool`)*
- [Share creative assets](operations/creative-asset-share.json) (POST /creative/asset/share/)：Share creative assets with other advertiser accounts. *(Permission: `Creative Management > Creative tool`)*
- [Create a welcome message within an ad account](operations/creative-auto-message-create.json) (POST /creative/auto_message/create/)：Create a welcome message within an ad account. *(Permission: `Creative Management > TikTok Message Management`)*
- [Get welcome messages within an ad account](operations/creative-auto-message-get.json) (GET /creative/auto_message/get/)：Get welcome messages within an ad account. *(Permission: `Creative Management > TikTok Message Management`)*
- [Get recommended CTAs](operations/creative-cta-recommend.json) (GET /creative/cta/recommend/)：You can get recommended CTAs that you can use to create or update your ads. *(Permission: `Creative Management > Creative Recommendation > CTA Recommendation`)*
- [Edit an image](operations/creative-image-edit.json) (POST /creative/image/edit/)：Edit an image according to the size you want as well as apply creative trimmings. *(Permission: `Creative Management > Creative tool`)*
- [Create a portfolio or an end card](operations/creative-portfolio-create.json) (POST /creative/portfolio/create/)：Create a portfolio or an end card. *(Permission: `Creative Management > Creative Recommendation > CTA Recommendation`)*
- [Delete portfolios or  end cards](operations/creative-portfolio-delete.json) (POST /creative/portfolio/delete/)：Delete portfolios or end cards. *(Permission: `Creative Management > Creative Recommendation > CTA Recommendation`)*
- [Get a portfolio or an end card by ID](operations/creative-portfolio-get.json) (GET /creative/portfolio/get/)：Get a portfolio or an end card by ID. *(Permission: `Creative Management > Creative Recommendation > CTA Recommendation`)*
- [Get portfolios or end cards within an ad account](operations/creative-portfolio-list.json) (GET /creative/portfolio/list/)：Get portfolios and end cards within an ad account. *(Permission: `Creative Management >  Creative Recommendation > CTA Recommendation`)*
- [Create a creative pre-review task](operations/creative-pre-review-task-create.json) (POST /creative/pre_review/task/create/)：Create a creative pre-review task. *(Permission: `Creative Management > Creative Pre-review`)*
- [Get the result of a creative pre-review task](operations/creative-pre-review-task-get.json) (GET /creative/pre_review/task/get/)：Get the result of a creative pre-review task. *(Permission: `Creative Management > Creative Pre-review`)*
- [(Deprecated) Create a Quick Optimization task](operations/creative-quick-optimization-create.json) (POST /creative/quick_optimization/create/)：Create a video optimization task simply and quickly. *(Permission: `Creative Management > Creative tool`)*
- [Creative basic reports](operations/creative-report-get.json) (GET /creative/report/get/)：Use this endpoint to run a report of creative assets. *(Permission: `Creative Management > Get Creative Report`)*
- [Get Smart Text recommendations](operations/creative-smart-text-feedback.json) (POST /creative/smart_text/feedback/)：Send back the text being used. *(Permission: `Creative Management > Creative Recommendation > Smart Text`)*
- [Get Smart Text recommendations](operations/creative-smart-text-generate.json) (POST /creative/smart_text/generate/)：Use smart text. *(Permission: `Creative Management > Creative Recommendation > Smart Text`)*
- [(Deprecated) Create a Smart Video task](operations/creative-smart-video-create.json) (POST /creative/smart_video/create/)：Generate smart video. *(Permission: `Creative Management > Creative tool`)*
- [(Deprecated) Get the status of a task](operations/creative-status-get.json) (GET /creative/status/get/)：Get the task status of the asynchronous creative endpoints. *(Permission: `Creative Management > Creative tool`)*
- [(Deprecated) Create a Smart Video Soundtrack task](operations/creative-video-soundtrack-create.json) (POST /creative/video_soundtrack/create/)：Create a Smart Video Soundtrack task. *(Permission: `Creative Management > Creative tool`)*
- [Get popular tracks from the Commercial Music Library](operations/discovery-cml-trending-list.json) (GET /discovery/cml/trending_list/)：Get popular tracks from the Commercial Music Library. *(Permission: `Creative Management > Discovery`)*
- [Get trending videos related to tracks](operations/discovery-cml-video-list.json) (GET /discovery/cml/video_list/)：Get trending videos related to tracks. *(Permission: `Creative Management > Discovery`)*
- [Get details of a popular hashtag](operations/discovery-detail.json) (GET /discovery/detail/)：Get details of a popular hashtag. *(Permission: `Creative Management > Discovery`)*
- [Get trending search keywords](operations/discovery-trending-search.json) (GET /discovery/trending/search/)：Get trending search keywords. *(Permission: `Creative Management > Discovery`)*
- [Get recommended search keywords](operations/discovery-trending-search-keyword.json) (GET /discovery/trending/search/keyword/)：Get recommended search keywords. *(Permission: `Creative Management > Discovery`)*
- [Get popular hashtags](operations/discovery-trending-list.json) (GET /discovery/trending_list/)：Get popular hashtags. *(Permission: `Creative Management > Discovery`)*
- [Get trending videos related to hashtags](operations/discovery-video-list.json) (GET /discovery/video_list/)：Get trending videos related to hashtags. *(Permission: `Creative Management > Discovery`)*
- [(Deprecated) Get all videos](operations/dynamic-scene-get.json) (GET /dynamic_scene/get/)：Use this endpoint to get all videos that are generated from a material package. *(Permission: `Creative Management > Dynamic Scene > Core Functions`)*
- [(Deprecated) Submit materials](operations/dynamic-scene-material-submit.json) (POST /dynamic_scene/material/submit/)：Use this endpoint to submit materials for dynamic scene creation. *(Permission: `Creative Management > Dynamic Scene > Core Functions`)*
- [(Deprecated) Run a report](operations/dynamic-scene-report-get.json) (GET /dynamic_scene/report/get/)：Use this endpoint to run a report of dynamic scene videos. *(Permission: `Creative Management > Dynamic Scene > Core Functions`)*
- [(Deprecated) Create an async task](operations/dynamic-scene-task-create.json) (POST /dynamic_scene/task/create/)：Use this endpoint to create a task that generates videos. You can get a maximum of 8 videos for each task. *(Permission: `Creative Management > Dynamic Scene > Core Functions`)*
- [(Deprecated) Get the results of an async task](operations/dynamic-scene-task-get.json) (GET /dynamic_scene/task/get/)：Use this endpoint to get task results. *(Permission: `Creative Management > Dynamic Scene > Core Functions`)*
- [Finish a chunk upload task](operations/file-finish-upload.json) (POST /file/finish/upload/)：Finish chunk upload. *(Permission: `No permission needed.`)*
- [Get the statuses of HTML end card files](operations/file-html-get.json) (GET /file/html/get/)：Get the statuses of HTML end card files. *(Permission: `Creative Management > Creative tool`)*
- [Upload an HTML end card file](operations/file-html-upload.json) (POST /file/html/upload/)：Upload an HTML end card file. *(Permission: `Creative Management > Creative tool`)*
- [Get info about images](operations/file-image-ad-info.json) (GET /file/image/ad/info/)：Get image information. *(Permission: `Creative Management > Image Management > Read Image Library`)*
- [Search for images](operations/file-image-ad-search.json) (GET /file/image/ad/search/)：Search for image creative in an advertising account's material library. *(Permission: `Creative Management > Image Management >Read Image Library`)*
- [Update the name of an image](operations/file-image-ad-update.json) (POST /file/image/ad/update/)：Update image name. *(Permission: `Creative Management > Image Management > Create and Update Images`)*
- [Upload an image](operations/file-image-ad-upload.json) (POST /file/image/ad/upload/)：Upload an image to the creative repository. *(Permission: `Creative Management > Image Management > Create and Update Images`)*
- [Get the music list](operations/file-music-get.json) (GET /file/music/get/)：Get music list. *(Permission: `Creative Management > Music management > Read music library`)*
- [Upload a piece of music](operations/file-music-upload.json) (POST /file/music/upload/)：Upload music. *(Permission: `Creative Management > Music management > Upload music file`)*
- [Check the names of files](operations/file-name-check.json) (GET /file/name/check/)：Check the names of files. *(Permission: `Creative Management  > File Name Check`)*
- [Start a file chunk upload task](operations/file-start-upload.json) (POST /file/start/upload/)：Start chunked file upload. *(Permission: `No permission needed.`)*
- [Upload a file](operations/file-temporarily-upload.json) (POST /file/temporarily/upload/)：Upload a file. *(Permission: `No permission needed.`)*
- [Transfer a file chunk](operations/file-transfer-upload.json) (POST /file/transfer/upload/)：Transfer file chunk. *(Permission: `No permission needed.`)*
- [Get info about videos](operations/file-video-ad-info.json) (GET /file/video/ad/info/)：Get video information. *(Permission: `Creative Management > Video Management > Read Video Library`)*
- [Search for videos](operations/file-video-ad-search.json) (GET /file/video/ad/search/)：Search for a video. *(Permission: `Creative Management > Video Management > Read Video Library`)*
- [Update the name of a video](operations/file-video-ad-update.json) (POST /file/video/ad/update/)：Update video name. *(Permission: `Creative Management > Video Management > Create and Update Videos`)*
- [Upload a video](operations/file-video-ad-upload.json) (POST /file/video/ad/upload/)：Upload a video. *(Permission: `Creative Management > Video Management > Create and Update Videos`)*
- [Get suggested thumbnails for a video](operations/file-video-suggestcover.json) (GET /file/video/suggestcover/)：Get suggested thumbnails. *(Permission: `Creative Management > Video Management > Generate Thumbnails for Videos`)*
- [Create an identity](operations/identity-create.json) (POST /identity/create/)：Create an identity. *(Permission: `Creative Management > TikTok Posts Management > Create Identity`)*
- [Delete an identity](operations/identity-delete.json) (POST /identity/delete/)：Delete an identity. *(Permission: `Creative Management > TikTok Posts Management > Delete Identity`)*
- [Get the identity list](operations/identity-get.json) (GET /identity/get/)：Get the identity list. *(Permission: `Creative Management > TikTok Posts Management > Query Identity`)*
- [Get info about an identity](operations/identity-info.json) (GET /identity/info/)：Get info about an identity. *(Permission: `Creative Management > TikTok Posts Management > Query Identity`)*
- [Get live videos under an identity](operations/identity-live-get.json) (GET /identity/live/get/)：Get live videos under an identity. *(Permission: `Creative Management > TikTok Posts Management > Query Identity`)*
- [Get music authorization info of a video](operations/identity-music-authorization.json) (GET /identity/music/authorization/)：Get music authorization info of a video. *(Permission: `Creative Management > TikTok Posts Management > Query Identity`)*
- [Get the available TikTok Series within an ad account](operations/identity-native-series-get.json) (GET /identity/native_series/get/)：Get the available TikTok Series within an ad account. *(Permission: `Creative management > TikTok Posts Management > Query identity`)*
- [Get posts under an identity](operations/identity-video-get.json) (GET /identity/video/get/)：Get videos under an identity. *(Permission: `Creative Management > TikTok Posts Management > Query Identity`)*
- [Get info about TikTok posts](operations/identity-video-info.json) (GET /identity/video/info/)：Get info about TikTok posts. *(Permission: `Creative Management > TikTok Posts Management > Query Identity`)*
- [Get the Page ID](operations/page-get.json) (GET /page/get/)：Get the page ID. *(Permission: `Creative Management > Instant Page Management > Instant Page Management`)*
- [Get form libraries](operations/page-library-get.json) (GET /page/library/get/)：Get form libraries. *(Permission: `Creative Management > Instant Page Management`)*
- [Delete a playable asset](operations/playable-delete.json) (POST /playable/delete/)：Delete a playable ad. *(Permission: `Creative Management > Playable Ads > Create/Manage Playable Ads`)*
- [Get playable assets](operations/playable-get.json) (GET /playable/get/)：Use this endpoint to get a list of playables. *(Permission: `Creative Management > Playable Ads > Read Playable Ads`)*
- [Save a playable asset](operations/playable-save.json) (POST /playable/save/)：Use this endpoint to save a playable. *(Permission: `Creative Management > Playable Ads > Create/Manage Playable Ads`)*
- [Upload a playable asset](operations/playable-upload.json) (POST /playable/upload/)：You can use this endpoint to upload Playable Ad contents. *(Permission: `Creative Management > Playable Ads > Create/Manage Playable Ads`)*
- [Check the status of a playable asset](operations/playable-validate.json) (GET /playable/validate/)：Check the status of the playable. *(Permission: `Creative Management > Playable Ads > Read Playable Ads`)*
- [Preview Upgraded Smart+ Ads](operations/smart-plus-ad-preview.json) (POST /smart_plus/ad/preview/)：Preview Upgraded Smart+ Ads. *(Permission: `Creative Management > Creative tool`)*
- [Apply an authorization code](operations/tt-video-authorize.json) (POST /tt_video/authorize/)：Apply authorization code. *(Permission: `Creative Management > TikTok Posts Management > Authorize TikTok Posts`)*
- [Get info about a Spark Ad post](operations/tt-video-info.json) (GET /tt_video/info/)：Get Spark Ad post. *(Permission: `Creative Management > TikTok Posts Management > Query TikTok Posts`)*
- [Get Spark Ad posts](operations/tt-video-list.json) (GET /tt_video/list/)：Get Spark Ad posts. *(Permission: `Creative Management > TikTok Posts Management > Authorize TikTok Posts`)*
- [Unbind a Spark Ad post](operations/tt-video-unbind.json) (POST /tt_video/unbind/)：Unbind Spark Ad post. *(Permission: `Creative Management > TikTok Posts Management > Authorize TikTok Posts`)*
- [Create a Smart Fix task](operations/video-fix-task-create.json) (POST /video/fix/task/create/)：Use this endpoint to create a task to detect and fix video issues. *(Permission: `Creative Management  > Smart Fix > Fix Task management`)*
- [Get the results of a Smart Fix task](operations/video-fix-task-get.json) (GET /video/fix/task/get/)：Use this endpoint to get smart fix task results. *(Permission: `Creative Management > Smart Fix Fix > Fix Task management`)*
