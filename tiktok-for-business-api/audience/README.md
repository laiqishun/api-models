---
title: TikTok for Business Audience Management API
description: "Custom audiences creation, updates, reading, lookalikes, and sharing."
---

# TikTok for Business Audience Management API

Custom audiences creation, updates, reading, lookalikes, and sharing. (21 operations, Marketing API `v1.3`, base URL `https://business-api.tiktok.com/open_api/v1.3`).

## API List

- [Get details of potential audiences](operations/audience-insight-info.json) (POST /audience/insight/info/)：Get details of potential audiences. *(Permission: `Audience Management > Read Custom Audiences`)*
- [Get details of audience overlap](operations/audience-insight-overlap.json) (GET /audience/insight/overlap/)：Get details of audience overlap. *(Permission: `Audience Management > Read Custom Audiences`)*
- [Apply audiences to ad groups](operations/dmp-custom-audience-apply.json) (POST /dmp/custom_audience/apply/)：Apply audience to or disconnect audience from multiple ad groups. *(Permission: `Audience Management > Create and Update Custom Audiences`)*
- [Get the application log of audiences](operations/dmp-custom-audience-apply-log.json) (GET /dmp/custom_audience/apply/log/)：Get the latest application log of custom audiences. *(Permission: `Audience Management > Create and Update Custom Audiences`)*
- [Create an audience by file](operations/dmp-custom-audience-create.json) (POST /dmp/custom_audience/create/)：Create audience by file. *(Permission: `Audience Management > Create and Update Custom Audiences`)*
- [Delete audiences](operations/dmp-custom-audience-delete.json) (POST /dmp/custom_audience/delete/)：Delete an audience. *(Permission: `Audience Management > Create and Update Custom Audiences`)*
- [Upload an audience file](operations/dmp-custom-audience-file-upload.json) (POST /dmp/custom_audience/file/upload/)：Upload audience files. *(Permission: `Audience Management > Create and Update Custom Audiences`)*
- [Get audience details](operations/dmp-custom-audience-get.json) (GET /dmp/custom_audience/get/)：Get audience details. *(Permission: `Audience Management > Read Custom Audiences`)*
- [Get all audiences](operations/dmp-custom-audience-list.json) (GET /dmp/custom_audience/list/)：Get all audiences. *(Permission: `Audience Management > Read Custom Audiences`)*
- [Create a lookalike audience](operations/dmp-custom-audience-lookalike-create.json) (POST /dmp/custom_audience/lookalike/create/)：Create lookalike audience. *(Permission: `Audience Management > Create and Update Custom Audiences`)*
- [Refresh a lookalike audience](operations/dmp-custom-audience-lookalike-update.json) (POST /dmp/custom_audience/lookalike/update/)：Manually refresh a Lookalike Audience. *(Permission: `Audience Management > Create and Update Custom Audiences`)*
- [Create an audience by rule](operations/dmp-custom-audience-rule-create.json) (POST /dmp/custom_audience/rule/create/)：Create audience by rule. *(Permission: `Audience Management > Create and Update Custom Audiences`)*
- [Share audiences](operations/dmp-custom-audience-share.json) (POST /dmp/custom_audience/share/)：Ad account owners, or users in Admin or Operator roles can share custom audiences with other advertisers. *(Permission: `Audience Management > Share Custom Audiences`)*
- [Cancel the sharing of an audience](operations/dmp-custom-audience-share-cancel.json) (POST /dmp/custom_audience/share/cancel/)：Ad account owners, or users in Admin or Operator roles can stop sharing custom audiences with other advertisers. *(Permission: `Audience Management > Share Custom Audiences`)*
- [Get the sharing log of an audience](operations/dmp-custom-audience-share-log.json) (GET /dmp/custom_audience/share/log/)：Ad account owners, or users in Admin or Operator roles can get the sharing log of a custom audience. *(Permission: `Audience Management > Share Custom Audiences`)*
- [Update an audience](operations/dmp-custom-audience-update.json) (POST /dmp/custom_audience/update/)：Update details of an audience. *(Permission: `Audience Management > Create and Update Custom Audiences`)*
- [Create a Saved Audience](operations/dmp-saved-audience-create.json) (POST /dmp/saved_audience/create/)：Create a Saved Audience. *(Permission: `Audience Management > Create and Update Custom Audiences`)*
- [Delete Saved Audiences](operations/dmp-saved-audience-delete.json) (POST /dmp/saved_audience/delete/)：Delete Saved Audiences. *(Permission: `Audience Management > Create and Update Custom Audiences`)*
- [Get details of Saved Audiences](operations/dmp-saved-audience-list.json) (GET /dmp/saved_audience/list/)：Get the details of Saved Audiences. *(Permission: `Audience Management > Read Custom Audiences`)*
- [Create/Delete an audience segment](operations/segment-audience.json) (POST /segment/audience/)：You can use this endpoint to create or delete audience segments. *(Permission: `Audience Management > Create and Update Custom Audiences`)*
- [Add/Delete audience segment mappings](operations/segment-mapping.json) (POST /segment/mapping/)：You can use this endpoint to add mappings to audience segments. *(Permission: `Audience Management > Create and Update Custom Audiences`)*
