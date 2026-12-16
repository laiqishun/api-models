---
title: Fulfillment Inbound API v0 — preserved operations
description: "官方仍保留的 6 个 FBA Inbound v0 查询接口，包含货件、货件商品、标签、提单及预处理说明。创建和更新入库计划使用上一级的 v2024-03-20 接口。"
---

# Fulfillment Inbound API v0

本目录收录 Amazon 当前模型中保留的 6 个 GET 操作。创建计划、创建或修改货件、装箱和运输确认流程使用 [v2024-03-20](../README.md)，按目标操作的 JSON 文档生成请求。

## 接口发现

```bash
zn-eco skills get --path "amazon-sp-api fulfillment-inbound-api v0"
zn-eco skills get --path "amazon-sp-api fulfillment-inbound-api v0 operations getShipments"
```

读取下表链接的 operation JSON，使用 `paths` 中的 HTTP 方法、原始路径和参数定义。业务代理路径为 `/proxy/{site}` 加原始路径，`site` 按目标店铺大区选择 `na`、`eu` 或 `fe`。模型中的 `host` 是 Amazon 的 NA 示例域名，不决定实际店铺的大区。

## API List

| 操作 | 方法和原始路径 | 用途 |
| --- | --- | --- |
| [getShipments](operations/getShipments.json) | `GET /fba/inbound/v0/shipments` | 按货件编号、状态或更新时间筛选货件。 |
| [getShipmentItemsByShipmentId](operations/getShipmentItemsByShipmentId.json) | `GET /fba/inbound/v0/shipments/{shipmentId}/items` | 查询一个货件的商品、发货数量和接收数量。 |
| [getShipmentItems](operations/getShipmentItems.json) | `GET /fba/inbound/v0/shipmentItems` | 按更新时间或分页令牌查询货件商品。 |
| [getLabels](operations/getLabels.json) | `GET /fba/inbound/v0/shipments/{shipmentId}/labels` | 获取货箱或托盘标签。 |
| [getBillOfLading](operations/getBillOfLading.json) | `GET /fba/inbound/v0/shipments/{shipmentId}/billOfLading` | 获取 Amazon 合作承运商 LTL/FTL 货件的提单。 |
| [getPrepInstructions](operations/getPrepInstructions.json) | `GET /fba/inbound/v0/prepInstructions` | 按目标国家查询商品预处理及贴标要求。 |

## 按货件编号查询

查询货件详情使用 `getShipments`，货件编号放在 query 中：

```text
GET /proxy/{site}/fba/inbound/v0/shipments
QueryType=SHIPMENT
ShipmentIdList=<shipmentConfirmationId>
MarketplaceId=<货件所属商城ID>
```

`QueryType` 和 `MarketplaceId` 是必填参数；按货件编号筛选时传 `ShipmentIdList`。商城 ID 从 [marketplace-ids.md](../../offline-docs/marketplace-ids.md) 选择。`QueryType=DATE_RANGE` 和 `NEXT_TOKEN` 的参数组合见 operation JSON。

查询该货件的商品明细使用 `getShipmentItemsByShipmentId`：

```text
GET /proxy/{site}/fba/inbound/v0/shipments/{shipmentId}/items
```

此操作的 `MarketplaceId` 已弃用，不传。另一个列表操作 `getShipmentItems` 的 `QueryType` 仅支持 `DATE_RANGE` 和 `NEXT_TOKEN`，其必填参数及筛选方式与 `getShipments` 不同。

## 获取货箱标签

按官方大小写传 `PageType`、`LabelType` 和 `PackageLabelsToPrint`。下面示例需替换店铺 ID、货件编号和真实箱号，并确认目标商城支持该纸型：

```bash
zn-eco http GET /proxy/fe/fba/inbound/v0/shipments/FBA15GKDM64H/labels --module amazon-sp-api \
  --headers '{"x-account-id":"<店铺ID>"}' \
  --query '{"PageType":"PackageLabel_A4_2","LabelType":"UNIQUE","NumberOfPackages":1,"PackageLabelsToPrint":["FBA15GKDM64HU000001"]}'
```

`PackageLabelsToPrint` 是字符串数组，代理按官方 Swagger 2 默认的 CSV 格式转发，例如 `PackageLabelsToPrint=box1,box2`。已拼好的 CSV 字符串也可直接传；query 放在 `--query` 中。

若上游提示 `Value null at 'cartonIdList'`，检查是否缺少 `PackageLabelsToPrint`。`cartonIdList` 是该错误引用的内部字段，不是此操作的官方 query 参数；`NumberOfPackages` 仅表示数量，不能替代箱号列表。箱号必须来自已提交的 Feed `CartonId` 或新版 `listShipmentBoxes` 的 `boxID`，不能按货件编号自行推算。

若提示 `We are not able to fetch carrier labels while it is required`，继续核对货件的运输和标签条件，不能仅凭该错误判定 query 丢失：

1. 新版流程须在打印前成功完成 `confirmTransportationOptions`，自选承运商也适用；查询对应 `getInboundOperationStatus` 确认异步操作已成功。此处先检查现有状态，不自动重新选择或确认运输方案。
2. 通过新版 `getShipment` 的 `selectedTransportationOptionId` 和 `listTransportationOptions` 核对已选方案的 `shippingSolution`、`shippingMode`、承运商。新版查询使用 `inboundPlanId` 和内部 `shipmentId`，不能直接填 `FBA...` 编号。
3. 分页读取 `listShipmentBoxes`，使用返回的真实 `boxId` 核对箱号和总箱数；`packageId` 是另一个字段。`PageType` 须符合目标商城及运输方式；例如官方仅将 `PackageLabel_Thermal_NonPCP` 描述为支持非合作承运商，不能将任一纸型视为所有货件通用。
4. 非合作承运商 LTL 货件必须提供 `PageSize`、`PageStartIndex`；`PageSize` 最大 1000。官方参数描述未说明起始下标从 0 还是 1 开始，不能给所有货件盲目补同一个下标。

错误文本中的 `GetValidPageTypesForShipment` 未在当前公开的 Fulfillment Inbound v0/v2024-03-20 模型中定义，不能据此编造 SP-API 路径。仍失败时核对卖家后台是否能打印，并保留上游错误正文和 `x-amzn-RequestId` 供继续排查。

## 版本与编号

- v0 的 `{shipmentId}`、`ShipmentIdList` 使用确认货件编号，即标签上的 `FBA...` 编号；它对应新版货件信息中的 `shipmentConfirmationId`。
- v2024-03-20 的 `shipmentId` 是新版内部货件 ID，与上述确认货件编号不同。取得新版货件 ID 和 `inboundPlanId` 后，按 [getShipment](../operations/getShipment.json) 或 [listShipmentItems](../operations/listShipmentItems.json) 的文档调用。
- 异步操作状态属于 v2024-03-20，直接读取 [getInboundOperationStatus](../operations/getInboundOperationStatus.json)：`GET /inbound/fba/2024-03-20/operations/{operationId}`，不嵌套在 `inboundPlans/{inboundPlanId}` 下。

## 权限和条件参数

官方角色映射列出本目录操作支持 `NA / EU / FE`，要求 `Amazon Fulfillment` 角色。再按每个 operation 的参数描述核对目标国家、承运方式、标签类型等条件。

- `getPrepInstructions` 必填 `ShipToCountryCode`，预处理要求随目标国家不同；商品选择字段见 JSON。
- `getLabels` 必填 `PageType`、`LabelType`；非合作承运商 LTL 货件还要求 `PageSize`、`PageStartIndex`。`PackageLabelsToPrint` 必须对应 Feed 的 `CartonId` 或新版 `listShipmentBoxes` 返回的 `boxID`。
- 403 的空 `details` 不能区分路径、权限、token 或货件归属问题。失败后先对照当前 operation 文档检查请求，再决定后续处理。

## 来源

- 核验日期：2026-10-21。
- 官方模型：[fulfillmentInboundV0.json](https://github.com/amzn/selling-partner-api-models/blob/dcb0ef91655a34cd3a25062df22be274342f1962/models/fulfillment-inbound-api-model/fulfillmentInboundV0.json)，文件最近更新于 2026-07-29。各 JSON 保留该模型的接口定义、响应和传递引用的 schema，以及原始许可证信息。
- 保留范围及编号说明：[Migrating Fulfillment Inbound workflows — Preserved workflows](https://developer-docs.amazon/sp-api/docs/migrating-fulfillment-inbound-workflows#preserved-workflows)。
- 打印前置条件：[Migrating Fulfillment Inbound workflows — Confirm the transportation request](https://developer-docs.amazon/sp-api/docs/migrating-fulfillment-inbound-workflows#confirm-the-transportation-request)。
- 地区与角色：[Role Mappings — Fulfillment Inbound API v0](https://developer-docs.amazon/sp-api/docs/role-mappings#fulfillment-inbound-api-v0)。
