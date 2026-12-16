---
title: TikTok for Business Ad Comments API
description: "Ad comment reading, moderation/replying, and blocked word management."
---

# TikTok for Business Ad Comments API

Ad comment reading, moderation/replying, and blocked word management. (16 operations, Marketing API `v1.3`, base URL `https://business-api.tiktok.com/open_api/v1.3`).

## API List

- [Check the statuses of words](operations/blockedword-check.json) (GET /blockedword/check/)：Check if a list of words is blocked. *(Permission: `Ad Comments > Blocked Word Management > Read Blocked Words`)*
- [Create blocked words](operations/blockedword-create.json) (POST /blockedword/create/)：Add words to the block list. *(Permission: `Ad Comments > Blocked Word Management > Write Blocked Words`)*
- [Delete blocked words](operations/blockedword-delete.json) (POST /blockedword/delete/)：Delete one or more blocked words. *(Permission: `Ad Comments > Blocked Word Management > Write Blocked Words`)*
- [Get blocked words](operations/blockedword-list.json) (GET /blockedword/list/)：Get the list of blocked words for an ad account. *(Permission: `Ad Comments > Blocked Word Management > Read Blocked Words`)*
- [Check the status of an export task (blocked words)](operations/blockedword-task-check.json) (GET /blockedword/task/check/)：Check the status of the export task. *(Permission: `Ad Comments > Blocked Word Management > Read Blocked Words`)*
- [Create an export task (blocked words)](operations/blockedword-task-create.json) (POST /blockedword/task/create/)：Create a task to export blocked words. *(Permission: `Ad Comments > Blocked Word Management > Read Blocked Words`)*
- [Download exported data](operations/blockedword-task-download.json) (GET /blockedword/task/download/)：Download the exported blocked words. *(Permission: `Ad Comments > Blocked Word Management > Read Blocked Words`)*
- [Update a blocked word](operations/blockedword-update.json) (POST /blockedword/update/)：Replace a blocked word with another word. *(Permission: `Ad Comments > Blocked Word Management > Write Blocked Words`)*
- [Delete a comment](operations/comment-delete.json) (POST /comment/delete/)：For users who added comments to TikTok ads that are created by users linked to Customized User or TTBA types of identities, they can delete their own comments. *(Permission: `Ad Comments > Ad Comment Management > Write Comments`)*
- [Get comments](operations/comment-list.json) (GET /comment/list/)：Get comments for your ads. *(Permission: `Ad Comments > Ad Comment Management > Read Comments`)*
- [Reply to a comment](operations/comment-post.json) (POST /comment/post/)：Reply to comments. *(Permission: `Ad Comments > Ad Comment Management > Write Comments`)*
- [Get related comments](operations/comment-reference.json) (GET /comment/reference/)：Get related comments. *(Permission: `Ad Comments > Ad Comment Management > Read Comments`)*
- [Update the statuses of comments](operations/comment-status-update.json) (POST /comment/status/update/)：Use this endpoint to change the status of a list of comments from public to hidden, or vice versa. *(Permission: `Ad Comments > Ad Comment Management > Write Comments`)*
- [Get the status of a comment export task](operations/comment-task-check.json) (GET /comment/task/check/)：Get comment export status. *(Permission: `Ad Comments > Ad Comment Management > Read Comments`)*
- [Create a comment export task](operations/comment-task-create.json) (POST /comment/task/create/)：Create comment export task. *(Permission: `Ad Comments > Ad Comment Management > Read Comments`)*
- [Download exported comments](operations/comment-task-download.json) (GET /comment/task/download/)：Download exported comments. *(Permission: `Ad Comments > Ad Comment Management > Read Comments`)*
