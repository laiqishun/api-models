---
title: Reporting
description: "Amazon Ads API group for asynchronous reporting operations."
---

# API List
- [createAsyncReport](operations/createAsyncReport.json) (POST /reporting/reports)：Creates a report request.
- [getAsyncReport](operations/getAsyncReport.json) (GET /reporting/reports/{reportId})：Gets a generation status of report by id. When `status` is `COMPLETED`, download the report from the returned `url`.
- [deleteAsyncReport](operations/deleteAsyncReport.json) (DELETE /reporting/reports/{reportId})：Deletes a report by id. Use this operation to cancel a report in a `PENDING` status.

## 代理调用路径

使用 `/proxy/{site}` 加上 operation 定义的原始 path；`site` 为当前店铺的大区 `na`、`eu` 或 `fe`，不要在重试时切换站点。

| 操作 | 代理请求示例 |
| --- | --- |
| 创建 | `POST /proxy/na/reporting/reports` |
| 查询 | `GET /proxy/na/reporting/reports/{reportId}` |
| 删除/取消 | `DELETE /proxy/na/reporting/reports/{reportId}` |

请求均应携带 `X-Account-Id` 和 `Amazon-Advertising-API-Scope`。创建请求的 body、Content-Type 及删除的状态约束以对应 operation 文档为准；删除操作先取得用户确认。`reportId` 使用真实响应值，仅为一个非空路径段。

**错误反例**：`POST /proxy/na/adsApi/v1/reporting/reports`。Reporting 不使用 `/adsApi/v1` 前缀，该前缀也不是全部 Ads API 的公共前缀。其他合法接口如 `/adsApi/v1/query/campaigns` 必须保留其原始 path，不能全局删除前缀。

路径或方法组合不匹配时，代理入口返回 HTTP 404 / `ret=30020`，`data.doc_path` 为 `amazon-ads-api reporting`。按该文档和响应提示修正方法、路径，保留当前站点；不原样重试错误路径，不通过重新授权或对令牌做额外编码解决。非法 HTTP 方法返回 400；契约文档不可用返回 503 / `ret=30023`，应联系管理员检查配置。

## 报表下载

查询状态为 `COMPLETED` 后直接使用响应中的 `url` 下载。不要拼接 `/reporting/reports/{reportId}/download`、`/data` 或 `/result`，也不要将下载 URL 包装为 `/proxy/{site}` 请求。下载 URL 不附带紫鸟凭据或 Ads API 授权 header；压缩 JSON 按需要解压并转换为 CSV。
