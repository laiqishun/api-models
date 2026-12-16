---
title: Portfolios
description: "Amazon Ads API group for Portfolios management operations, covering both Ads API v1 (/adsApi/v1/.../portfolios) and Portfolios v3 (/portfolios, /portfolios/list, /portfolios/budget/usage)."
---

# API List

## Ads API v1
- [QueryPortfolio](operations/QueryPortfolio.json) (POST /adsApi/v1/query/portfolios)：Query portfolios across ad products with unified Ads API v1 filters and pagination.
- [CreatePortfolio](operations/CreatePortfolio.json) (POST /adsApi/v1/create/portfolios)：Create one or more portfolios using Ads API v1.
- [UpdatePortfolio](operations/UpdatePortfolio.json) (POST /adsApi/v1/update/portfolios)：Update one or more portfolios (name, state, budget policy/amount/dates) using Ads API v1.

## Portfolios v3
- [ListPortfolios](operations/ListPortfolios.json) (POST /portfolios/list)：List portfolios for a profile (`Amazon-Advertising-API-Scope`) with filters for portfolio IDs, names, states, and pagination; returns portfolio names, states, and budget configuration (`amount`, `currencyCode`, `startDate`, `endDate`, `policy`).
- [CreatePortfolios](operations/CreatePortfolios.json) (POST /portfolios)：Create one or more portfolios under a profile (`application/vnd.spPortfolio.v3+json`).
- [UpdatePortfolios](operations/UpdatePortfolios.json) (PUT /portfolios)：Update one or more portfolios under a profile (`application/vnd.spPortfolio.v3+json`).
- [portfolioBudgetUsage](operations/portfolioBudgetUsage.json) (POST /portfolios/budget/usage)：Retrieve budget usage percentage and spend details for specified portfolio IDs (`application/vnd.portfoliobudgetusage.v1+json`).

## 版本与请求头提示

- **Portfolios v3**（`/portfolios/list`、`/portfolios`）需使用 `Amazon-Advertising-API-Scope`（profileId）与专用媒体类型 `application/vnd.spPortfolio.v3+json`；`portfolioBudgetUsage` 使用 `application/vnd.portfoliobudgetusage.v1+json`。
- **Ads API v1**（`/adsApi/v1/{query|create|update}/portfolios`）使用 `application/json` 与统一 Ads API v1 鉴权头（详见各 operation JSON 中的 `components.parameters`）。
