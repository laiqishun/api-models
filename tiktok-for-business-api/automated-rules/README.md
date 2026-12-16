---
title: TikTok for Business Automated Rules API
description: "Automated campaign/ad-group/ad optimization rules creation, updates, and status queries."
---

# TikTok for Business Automated Rules API

Automated campaign/ad-group/ad optimization rules creation, updates, and status queries. (8 operations, Marketing API `v1.3`, base URL `https://business-api.tiktok.com/open_api/v1.3`).

## API List

- [Bind/Unbind rules](operations/optimizer-rule-batch-bind.json) (POST /optimizer/rule/batch_bind/)：Bind objects to rules. *(Permission: `Automated Rules > Create and Update Automated Rules`)*
- [Create rules](operations/optimizer-rule-create.json) (POST /optimizer/rule/create/)：Create an automated rule. *(Permission: `Automated Rules > Create and Update Automated Rules`)*
- [Get rules by ID](operations/optimizer-rule-get.json) (GET /optimizer/rule/get/)：Get rules by rule IDs. *(Permission: `Automated Rules > Read Automated Rules`)*
- [Get rules by filters](operations/optimizer-rule-list.json) (GET /optimizer/rule/list/)：Get rules based on the values of certain filters. *(Permission: `Automated Rules > Read Automated Rules`)*
- [Get result details](operations/optimizer-rule-result-get.json) (GET /optimizer/rule/result/get/)：Get result details. *(Permission: `Automated Rules > Read Automated Rules`)*
- [Get rule results](operations/optimizer-rule-result-list.json) (GET /optimizer/rule/result/list/)：Get rule results. *(Permission: `Automated Rules > Read Automated Rules`)*
- [Update rules](operations/optimizer-rule-update.json) (POST /optimizer/rule/update/)：Update an automated rule. *(Permission: `Automated Rules > Create and Update Automated Rules`)*
- [Update the statuses of rules](operations/optimizer-rule-update-status.json) (POST /optimizer/rule/update/status/)：Turn on, turn off, or delete a group of rules. *(Permission: `Automated Rules > Create and Update Automated Rules`)*
