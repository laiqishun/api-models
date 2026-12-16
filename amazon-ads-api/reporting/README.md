---
title: Reporting
description: "Amazon Ads API group for reporting operations, covering both Reporting API v1 (unified multi-dimensional reports under /adsApi/v1) and legacy Reporting API v3 (/reporting/reports, deprecated on 2027-06-30)."
---

# API List

## Reporting API v1 (Recommended · Unified Multi-Dimensional Reporting)
- [AdsApiv1CreateReport](operations/AdsApiv1CreateReport.json) (POST /adsApi/v1/create/reports)：Create a report. Supports multi-dimensional, cross-ad-product, and cross-account queries via field selection (`207 Multi-Status`).
- [AdsApiv1RetrieveReport](operations/AdsApiv1RetrieveReport.json) (POST /adsApi/v1/retrieve/reports)：Retrieve report status, metadata, and download URL by report ID (`207 Multi-Status`).
- [AdsApiv1DeleteReport](operations/AdsApiv1DeleteReport.json) (POST /adsApi/v1/delete/reports)：Delete a report by report ID (`207 Multi-Status`).

## Reporting API v3 (Legacy · Scheduled for Deprecation on 2027-06-30)
- [createAsyncReport](operations/createAsyncReport.json) (POST /reporting/reports)：Creates a report request.
- [getAsyncReport](operations/getAsyncReport.json) (GET /reporting/reports/{reportId})：Gets a generation status of report by id. When `status` is `COMPLETED`, download the report from the returned `url`.
- [deleteAsyncReport](operations/deleteAsyncReport.json) (DELETE /reporting/reports/{reportId})：Deletes a report by id. Use this operation to cancel a report in a `PENDING` status.

## 版本选择与迁移说明

- **Reporting API v1（推荐）**：新一代统一报表接口，支持自由组合指标/维度字段、跨广告产品（SP/SB/SD/ST/DSP）及跨账号查询；所有操作均为 `POST /adsApi/v1/{create|retrieve|delete}/reports`，使用 `application/json`，返回 `207 Multi-Status`。
- **Reporting API v3（存量兼容，将于 2027-06-30 正式下线）**：基于预定义 `reportTypeId` 的异步离线报表接口，路径为 `/reporting/reports` 与 `/reporting/reports/{reportId}`；新开发需求优先采用 v1，存量调用请按官方公告提前迁移至 v1。

## 代理调用路径

使用 `/proxy/{site}` 加上 operation 定义的原始 path；`site` 为当前店铺的大区 `na`、`eu` 或 `fe`，不要在重试时切换站点。

| 版本 | 操作 | 代理请求示例 |
| --- | --- | --- |
| Reporting v1 | 创建 | `POST /proxy/na/adsApi/v1/create/reports` |
| Reporting v1 | 查询 | `POST /proxy/na/adsApi/v1/retrieve/reports` |
| Reporting v1 | 删除 | `POST /proxy/na/adsApi/v1/delete/reports` |
| Reporting v3 | 创建 | `POST /proxy/na/reporting/reports` |
| Reporting v3 | 查询 | `GET /proxy/na/reporting/reports/{reportId}` |
| Reporting v3 | 删除/取消 | `DELETE /proxy/na/reporting/reports/{reportId}` |

调用 v3 时请求均应携带 `X-Account-Id` 和 `Amazon-Advertising-API-Scope`；调用 v1 时按对应 operation 文档传递鉴权头与 `accessRequestedAccounts`。创建请求的 body、Content-Type 及删除的状态约束以对应 operation 文档为准；删除操作先取得用户确认。v3 的 `reportId` 使用真实响应值，仅为一个非空路径段。

**错误反例**：`POST /proxy/na/adsApi/v1/reporting/reports`。v3 路径 `/reporting/reports` 不带 `/adsApi/v1` 前缀，不能把 v3 路径拼在 `/adsApi/v1` 下；反之，v1 合法路径 `/adsApi/v1/create/reports`、`/adsApi/v1/retrieve/reports`、`/adsApi/v1/delete/reports` 以及 `/adsApi/v1/query/campaigns` 等必须保留原始 path，不能混用或随意增删前缀。

路径或方法组合不匹配时，代理入口返回 HTTP 404 / `ret=30020`，`data.doc_path` 为 `amazon-ads-api reporting`。按该文档和响应提示修正方法、路径，保留当前站点；不原样重试错误路径，不通过重新授权或对令牌做额外编码解决。非法 HTTP 方法返回 400；契约文档不可用返回 503 / `ret=30023`，应联系管理员检查配置。

## 报表下载

查询报表就绪后直接使用响应中的下载 `url` 获取文件（v3 状态为 `COMPLETED`，v1 状态以响应 schema 为准）。不要拼接 `/reporting/reports/{reportId}/download`、`/data` 或 `/result`，也不要将下载 URL 包装为 `/proxy/{site}` 请求。下载 URL 不附带紫鸟凭据或 Ads API 授权 header；压缩文件按需要解压后解析。
