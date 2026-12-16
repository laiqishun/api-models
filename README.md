# API Models

This repository collects API model documentation in an AI-friendly, progressively disclosed format. It is designed so a reader or coding agent can start from a small index, choose the API family it needs, then drill down to module or group READMEs and final operation-level Swagger/OpenAPI JSON files.

The current dataset contains:

- [Amazon Selling Partner API Models](amazon-sp-api/README.md)
- [Amazon Ads API Models](amazon-ads-api/README.md)
- [Temu API Models](temu-api/README.md)
- [TikTok Shop API Models](tiktok-shop-api/README.md)
- [TikTok API for Business Models](tiktok-for-business-api/README.md)
- [Shopee API Models](shopee-api/README.md)
- [Lazada Open Platform API Models](lazada-api/README.md)
- [Mercado Libre API Models](mercado-libre-api/README.md)
- [SHEIN Open Platform API Models](shein-api/README.md)
- [AliExpress Open Platform API Models](aliexpress-api/README.md)

## Structure

Each top-level directory represents one API family or platform:

```text
api-models/
  amazon-sp-api/
  amazon-ads-api/
  temu-api/
  tiktok-shop-api/
  tiktok-for-business-api/
  shopee-api/
  lazada-api/
  mercado-libre-api/
  shein-api/
  aliexpress-api/
```

Inside an API family, the expected navigation pattern is:

```text
README.md
  -> API family README.md
     -> module or group README.md
        -> operation-level Swagger/OpenAPI JSON
```

This keeps broad discovery lightweight while still preserving the detailed endpoint schemas needed for implementation, validation, code generation, and AI-assisted development.

## Current Scope

`amazon-sp-api` contains processed Amazon Selling Partner API model documentation. Each module README summarizes the API area and links to focused operation files under `operations/`. Those operation JSON files are self-contained around a single endpoint and include the schemas needed by that endpoint.

`amazon-ads-api` contains processed Amazon Ads API model documentation. Its group READMEs are organized from the source OpenAPI operation tags and link to focused operation files under `operations/`.

`temu-api` contains processed Temu CN, US local, EU local, and global local API documentation. It follows the same progressive disclosure pattern, with regional routing guidance, group READMEs, operation-level Swagger 2.0 JSON files, and a CN offline data dictionary for reference values that otherwise live in source docs. CN coverage follows the [third-party ERP scope](temu-api/temu-cn-api/README.md#适用边界).

`tiktok-shop-api` contains processed TikTok Shop Partner Center API documentation. Each business module links to operation-level Swagger 2.0 JSON files; official Download Markdown source files are not included in the current tree.

`tiktok-for-business-api` contains processed TikTok API for Business (Marketing API v1.3) documentation covering 352 operations across 15 modules aligned with approved advertising permissions (including OAuth, Ad Accounts, Ads Management with GMV Max and Upgraded Smart+, Reporting with GMV Max reports, Audiences, Creative Assets, Pixels, DPA Catalogs, Creators, Comments, Automated Rules, Diagnosis, Measurement, Custom Conversions, and Tools), plus local offline reference docs (`offline-docs/`) for return codes, enumerations, and reporting metrics.

`shopee-api` contains Shopee Open Platform API documentation organized by business module. Each module links to operation-level Swagger 2.0 JSON files; rendered request, response, error, permission, tool, update-log, and example data are retained in `x-shopee-*` fields because Shopee does not provide a Markdown download source.

`lazada-api` contains Lazada Open Platform API references organized by official category. It includes operation-level Swagger 2.0 JSON models for the 378 catalog records across 35 categories; official request/response trees, errors, examples, endpoint regions, and SDK code are retained in `x-lazada-*` fields.

`mercado-libre-api` covers Mercado Libre APIs for local and cross-border sellers. Its business group READMEs link to individual Swagger 2.0 operations for listings, orders, shipments, billing, and other seller activities.

`shein-api` contains the public SHEIN API and Webhook catalog, with 256 operation models across 21 official categories. Mode applicability, source field trees, errors, and redacted example shapes are preserved per record.

`aliexpress-api` covers 497 public catalog entries across 36 categories and four additional POP product APIs from the integration guides. Each Swagger 2.0 model identifies the official API name and its TOP (`/sync?method=...`) or GOP (`/rest/...`) route. The module index groups APIs by business area and seller model.

## Future Scope

Additional API families can be added as sibling directories when they are processed into the same format. New API families should provide their own top-level README and follow the same progressive disclosure pattern so the root index remains stable and easy to scan.
