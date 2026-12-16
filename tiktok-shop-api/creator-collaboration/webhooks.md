---
title: TikTok Shop Creator Collaboration (Affiliate Seller) Webhooks
description: "Official webhook event definitions for TikTok Shop Affiliate Seller / Creator Collaboration."
---

# Affiliate Seller Webhooks

Configure shop webhook subscriptions via the shared Event APIs (`Get Shop Webhooks`, `Update Shop Webhook`, `Delete Shop Webhook`). Below are all 3 official Affiliate Seller webhook event definitions from TikTok Shop Partner Center.

## (33) New message listener

- Official Doc: https://partner.tiktokshop.com/docv2/page/33-new-message-listener

## Trigger scenario
When a creator sends a message to the seller.
## Data business parameters
| Parameter name | Data Type | Sample | Description |
| --- | --- | --- | --- |
| type | int64 | `33` | Webhook type, fixed to `33` for this webhook. |
| shop_id | string | `"7494049642642441621"` | TikTok shop ID. |
| tts_notification_id | string | `"7327112393057371910"` | ID of the webhook. |
| timestamp | int | `1644412885` | The UNIX timestamp when this webhook was triggered. |
| data | object |  |  |
| └index | string | `"1735032460678899"` | Index of the message in the conversation. A large index number corresponds to newer message. |
| └message_id | string | `"7451907556216407553"` | Message ID. |
| └conversation_id | string | `"7451873679308620048"` | ID of the conversation to which the message belongs. |
| └msg_type | string | `"TEXT"` | Message type, with possible values: <br>  <br> * TEXT <br> * PRODUCT_CARD <br> * TARGET_COLLABORATION_CARD <br> * FREE_SAMPLE_CARD |
| └content | string | `"Hello"` | Message content, in JSON serialized string. <br>  <br> * TEXT: {"content": "simple text"} <br> * PRODUCT_CARD: {"product_id": "12345"} <br> * TARGET_INVITATION_CARD: {"invitation_group_id": "1234"} <br> * FREE_SAMPLE_CARD: {"apply_id": "1234"} |
| └create_time | string | `1691411573` | Message creation time, represented as a Unix timestamp (seconds). |
| └sender | object |  |  |
| └└sender_im_user_id | string | `"2368694990397660924"` | ID in IM system for the sender. |
## Event example
```JSON
{
  "type": 33,
  "shop_id": "7494049642642441621",
  "tts_notification_id" : "7327112393057371910",
  "timestamp": 1644412885,
  "data": {
    "index": "1735032460678899",
    "message_id": "7451907556216407553",
    "conversation_id": "7451873679308620048",
    "msg_type": "TEXT",
    "content": "Hello",
    "create_time": "1691411573",
    "sender": {
      "sender_im_user_id": "2368694990397660924"
    }
  }
}
```

## (56) Sample Application Status Change

- Official Doc: https://partner.tiktokshop.com/docv2/page/urzvzank

## Trigger scenario
This webhook will trigger when the creator's sample application status changes.
## Data business parameters
| **Parameter name** | **Data Type** | **Sample** | **Description** |
| --- | --- | --- | --- |
| type | int | `56` | The ID of the webhook type. |
| tts_notification_id | string | `"7327112393057371910"` | The ID of the notification. |
| shop_id | string | `"7494049642642441621"` | TikTok shop ID |
| timestamp | int | `1644412885` | The UNIX timestamp when this webhook was triggered. |
| data | object |  |  |
| └application_id | string | `"123456"` | The id of the sample application |
| └new_status | string | `"PENDING"` | The status of sample applications. <br> The possible enumerated values are: <br>  <br> * `PENDING`: The sample application is waiting for the seller's review. <br> * `AWAITING_SHIPMENT`: The application is approved, and the seller needs to ship the sample. <br> * `SHIPPED`: The sample has been shipped by the seller and is waiting for the creator to receive the package. <br> * `CONTENT_PENDING`: The creator has received the sample package and is expected to create content. <br> * `REJECT_CANCELLED`: The sample application has been rejected by the seller. <br> * `OVERDUE_CANCELLED`: The sample application has expired due to being overdue. <br> * `UNFULFILL_CANCELLED`: The creator did not fulfill the commitment to create content within the agreed timeframe. <br> * `DEL_OPEN_COLLAB`: Open collaboration has been deleted. <br> * `SELLER_NOT_SHIP_CANCELLED`: The seller did not ship the sample within the required timeframe. <br> * `WITHDRAW_CANCELLED`: The creator withdrew the sample application before the seller approved it. <br> * `UNFULFILLABLE_CANCELLED`: The application was cancelled due to reasons beyond the creator's control, making it impossible to create content. <br> * `OPS_CANCELLED`: The application was manually cancelled by operations staff. <br> * `OPS_FAILED`: The application was marked as failed by operations staff. <br> * `OPS_COMPLETED`: The application was manually marked as completed by operations staff. <br> * `COMPLETED`: The application is complete, and the creator has posted the content. <br>  <br> This field allows for tracking the status of a sample application throughout its lifecycle, providing visibility into each stage of the process for sellers and creators. |
| └creator | []object |  | Creator detailed information. It includes various details such as the creator's TikTok user name and TikTok user id. |
| └└creator_open_id | string | `"uACafQAAAABmUU2qon4R0vUYvUVS3QC6CICP2m5A2-wd77j8R9G0yg"` | Creator Open ID. [More details](https://partner.tiktokshop.com/docv2/page/3obfokj6) |
| └product | []object |  | Product information. |
| └└id | string | `"1729859829942358814"` | The product identifier. |
| └└sku_id | string | `"1729859567502267166"` | The unique id of product sku which the creator applied for as a sample. |
| └application_collaboration_source | string | "OPEN_COLLABORATION" | The collaboration source of the sample application.  <br> Possible values are <br> **OPEN_COLLABORATION** <br> **TARGET_COLLABORATION** <br> **AGENCY_CAMPAIGN_APPLY_BY_AGENCY** <br> **AGENCY_CAMPAIGN_APPLY_BY_CREATOR**  <br> **GROI, PLATFORM_SELLER_CAMPAIGN SELLER_RECRUITMENT_CAMPAIGN** <br> **RECRUITMENT_INVITATION** <br> The value reflects the actual source recorded for the application. |
| └target_collaboration_id | string | "7365861555575916210" | The target collaboration invitation ID for sample applications that come from target collaboration. It is returned only when available for the actual application source. |
| └tiktok_shop_campaign_id | string | "7487937356349474577" | The TikTok Shop campaign ID for sample applications that come from campaign collaboration. It is returned only when available for the actual application source. |
## Event example
```JSON
{
  "type": 56,
  "shop_id": "7494049642642441621",
  "tts_notification_id": "7327112393057371910",
  "timestamp": 1644412885,
  "data": {
    "application_id": "123456",
    "new_status": "PENDING",
    "creator": {
      "creator_open_id": "uACafQAAAABmUU2qon4R0vUYvUVS3QC6CICP2m5A2-wd77j8R9G0yg"
    },
    "product": {
      "id": "1729859829942358814",
      "sku_id": "1729859567502267166"
    }
    "application_collaboration_source": "OPEN_COLLABORATION",
    "target_collaboration_id": "7709868007057442578",
    "tiktok_shop_campaign_id": "7487937356349474577"
  }
}
```

## (87) Target Collaboration Status Change

- Official Doc: https://partner.tiktokshop.com/docv2/page/jrs1zw1v

## Trigger scenario
TikTok Shop sends this webhook when the status of a target collaboration changes for a shop that has authorized your app. The event reports the status of the collaboration as a whole, not an individual creator’s response to an invitation.
Use `shop_id` and `data.target_collaboration_id` to find the collaboration in your app. To retrieve its details, call [Query Target Collaboration Detail](https://partner.tiktokshop.com/docv2/page/query-target-collaboration-detail-202508).
## Data business parameters
All fields are required except `data.previous_status`.
| Parameter | Type | Required | Description | Example |
| --- | --- | --- | --- | --- |
| `type` | int | Yes | Identifies a target collaboration status change. Always `87`. | `87` |
| `tts_notification_id` | string | Yes | Unique ID of this notification. Use it to detect duplicate deliveries. | `"7327112393057371910"` |
| `shop_id` | string | Yes | ID of the shop that owns the target collaboration. | `"7494049642642441621"` |
| `timestamp` | int | Yes | Unix timestamp in seconds when TikTok Shop triggered the webhook. | `1797249600` |
| `data` | object | Yes | Details of the status change. | — |
| └`target_collaboration_id` | string | Yes | ID of the target collaboration whose status changed. | `"7365861555575916210"` <br>  |
| └`previous_status` <br>  | string | No | Status before the change. Optional. Your app must handle events that omit this field. | LIVE / EXPIRING / DELETING / ENDED |
| └`new_status` | string | Yes | Status after the change. Use this value to update the collaboration in your app. | LIVE / EXPIRING / DELETING / ENDED |
## Event example
In this example, the collaboration changes from LIVE to EXPIRING. These values illustrate one transition. They do not define the complete set of webhook statuses.
```JSON
{
  "type": 87,
  "tts_notification_id": "7327112393057371910",
  "shop_id": "7494049642642441621",
  "timestamp": 1797249600,
  "data": {
    "target_collaboration_id": "7365861555575916210",
    "previous_status": "LIVE",
    "new_status": "EXPIRING"
  }
}
```
