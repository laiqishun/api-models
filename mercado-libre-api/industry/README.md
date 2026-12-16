---
title: 美客多 行业专属业务 API
description: "药房、房产服务商与车辆信贷等需平台单独准入的接口。"
---

# API List
- [提交接受处方附件](operations/post-v1-prescription-attachment-accept.json) (POST /v1/prescription/attachment/accept)
- [下载处方附件](operations/get-v1-prescription-attachment-download.json) (GET /v1/prescription/attachment/download)
- [提交拒绝处方附件](operations/post-v1-prescription-attachment-reject.json) (POST /v1/prescription/attachment/reject)
- [查询处方附件列表](operations/get-v1-prescription-attachments.json) (GET /v1/prescription/attachments)
- [提交批量下载处方附件](operations/post-v1-prescription-attachments-download.json) (POST /v1/prescription/attachments/download)
- [提交房产服务商配置](operations/post-vis-transactions-hub-configurations-provider.json) (POST /vis-transactions-hub/configurations/provider)
- [查询房产服务商配置](operations/get-vis-transactions-hub-configurations-provider-provider-id.json) (GET /vis-transactions-hub/configurations/provider/{provider_id})
- [查询房产卖家服务配置](operations/get-vis-transactions-hub-configurations-seller-seller-id.json) (GET /vis-transactions-hub/configurations/seller/{seller_id})
- [更新房产服务商刊登](operations/put-vis-transactions-hub-providerid-entities-items.json) (PUT /vis-transactions-hub/{providerid}/entities/items)
- [提交房产服务商刊登标签](operations/post-vis-transactions-hub-providerid-entities-items-tags.json) (POST /vis-transactions-hub/{providerid}/entities/items/tags)
- [更新房产预约安排](operations/put-vis-transactions-hub-providerid-entities-schedules.json) (PUT /vis-transactions-hub/{providerid}/entities/schedules)
- [查询房产预约安排](operations/get-vis-transactions-hub-providerid-entities-schedules-schedule-id.json) (GET /vis-transactions-hub/{providerid}/entities/schedules/{schedule_id})
- [查询汽车预批贷款列表](operations/get-vis-loans-search.json) (GET /vis/loans/search)
- [查询汽车预批贷款详情](operations/get-vis-loans-credit-id.json) (GET /vis/loans/{credit_id})
