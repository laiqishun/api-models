---
title: Mercado Libre API Models
description: "按业务分组整理的美客多跨境及本土店 API 和紫鸟代理调用说明。"
---

# Module List

当前目录包含 668 个 operation（GET 442、POST 134、PUT 61、DELETE 31），按 HTTP 方法和官方路径模板归并。每个业务分组链接到单接口 Swagger 2.0 JSON。

命令使用官方相对路径和模块名 `mercado-libre-api`。代理前缀由服务端拼接，店铺凭证由 swarm 管理。

- [卖家与站点](./users/README.md)（38 个 operation）
- [商品与刊登](./items/README.md)（98 个 operation）
- [分类与属性](./categories/README.md)（16 个 operation）
- [目录与尺码表](./catalog/README.md)（45 个 operation）
- [库存与履约](./inventory/README.md)（14 个 operation）
- [订单与包裹](./orders/README.md)（23 个 operation）
- [物流与发货](./shipments/README.md)（91 个 operation）
- [售前问答](./questions/README.md)（12 个 operation）
- [售后消息](./messages/README.md)（16 个 operation）
- [退货与索赔](./claims/README.md)（51 个 operation）
- [促销](./promotions/README.md)（35 个 operation）
- [发票与结算](./billing/README.md)（70 个 operation）
- [广告](./advertising/README.md)（36 个 operation）
- [商品审核与品牌保护](./moderation/README.md)（10 个 operation）
- [经营指标](./metrics/README.md)（40 个 operation）
- [站点与地点](./locations/README.md)（27 个 operation）
- [应用与授权管理](./applications/README.md)（7 个 operation）
- [定价参考](./pricing/README.md)（25 个 operation）

- [行业专属业务](./industry/README.md)（14 个 operation）

## 官方来源

每份 operation 附有官方原文链接。基于请求示例生成的条目标记 `official-examples`。示例参数与响应字段用于定位和理解接口，参数必填性、完整响应和业务错误以对应的官方章节为准。

跨境和本土店共用模块及业务权限。授权记录的 site 为 CBT 时使用跨境章节；六个本土站点使用本土章节。共享接口按各自章节选择参数。

紫鸟授权、Token 刷新和通知分别走授权入口和回调入口。业务代理目录按 GET、POST、PUT 和 DELETE 登记。

[六国本土接口盘点](references/local-official-inventory.md) · [本土用户与应用](https://developers.mercadolibre.com.ar/es_ar/usuarios-y-aplicaciones) · [跨境官方文档盘点](references/official-doc-inventory.json) · [美客多 Global Selling](https://global-selling.mercadolibre.com/devsite/zh_cn/introduction-globalselling) · [紫鸟代理契约](https://markdown.fzzixun.com/d/77fcb946-637d-469e-bca8-e50751bf18ec/)
