# AliExpress source validation

## 2026-12-02 source review

The public catalog and API details were retrieved on 2026-12-02, with detail collection complete at 11:34:44 UTC+08:00. Sources were the [official API reference](https://open.aliexpress.com/doc/api.htm), its [public category response](https://open.aliexpress.com/handler/share/apidoc/getApiCategoryMixed), the detail request for each included API, and the Java SDK linked by the detail responses. The `openservice.aliexpress.com` directory timed out during this review.

| Check | Result |
|---|---:|
| Public catalog categories / records | 42 / 529 |
| Included AliExpress and shared categories / records | 36 / 497 |
| Separate MIRAVIA categories / records listed as excluded | 6 / 32 |
| Official integration solutions / guide-to-API references | 4 / 47 |
| Supplemental models from integration solutions | 4 |
| Guide reference with an empty public detail | 1 |
| Readable detail records / valid Swagger models | 501 / 501 |
| Exact API name and request-class matches in the official Java SDK | 501 / 501 |
| Unique documented HTTP operations | 922 |
| Request and response field nodes compared recursively | 12,909 |

The category comparison used category ID, API name or path, and HTTP methods. It found one added record and zero removals, category moves, or method changes. The [catalog scope](catalog-manifest.md) and [model manifest](manifest.md) account for each directory entry. All four guides were re-fetched. Their Chinese and English content matched the baseline, and the [guide-reference manifest](guide-reference-manifest.md) still accounts for all 47 references.

| API | Source difference and model update |
|---|---|
| [`/wl/gray/first`](system-tools/operations/wlGrayFirst.json) | Newly listed under System Tools. Detail ID `7625` documents GET and POST. The Java SDK class `WlGrayFirstRequest` and `GopExecutor` establish `/rest/wl/gray/first`. The detail marks the common `access_token` parameter optional and does not specify a business permission group. |
| [`aliexpress.offer.product.post`](pop-products/operations/aliexpressOfferProductPost.json) | Added `isv.7CHK_CARGO_PRICE_MUST_LESS_THAT_SKU_PRICE`. |
| [`aliexpress.pop.choice.product.edit`](semi-managed-products/operations/aliexpressPopChoiceProductEdit.json) | Added `CHK_POP_CHOICE_SKU_CHANGE_ERROR`. |
| [`aliexpress.draft.product.edit`](semi-managed-products/operations/aliexpressDraftProductEdit.json) | Added `isv.13CHK_SKU_LOGISTIC_ATTR_EMPTY`. |
| [`aliexpress.ds.freight.query`](dropshipping/operations/aliexpressDsFreightQuery.json) | Added `INVALID_PROVINCE_NAME`. |
| [`aliexpress.logistics.order.createorder`](logistics/operations/aliexpressLogisticsOrderCreateorder.json) | Added `-2`. |
| [`aliexpress.ds.product.get`](dropshipping/operations/aliexpressDsProductGet.json) | Detail ID changed from `13514` to `15457`, and the document timestamp and section IDs changed. The common parameters and endpoint field values match the earlier detail. |

Existing business request and response trees matched the current details. The raw SDK examples changed across all 500 earlier details. The sanitized metadata and response example shapes still match. `aliexpress.offer.redefining.getcanusedproductbysizetemplateid` continues to return a successful public detail response with an empty `apiList`. Its contract and lifecycle remain open. The new catalog entry is documented with its public detail and SDK evidence. App permissions, seller authorization and live API calls remain unverified for this review.

## 2026-11-03 baseline validation

Sources were the official public category and detail responses at `open.aliexpress.com` and the official SDK download linked by those detail responses.

| Check | Result |
|---|---:|
| Public catalog categories / records | 42 / 528 |
| Included AliExpress and shared categories / records | 36 / 496 |
| Excluded separate MIRAVIA categories / records | 6 / 32 |
| Unique included API names / detail document IDs | 496 / 496 |
| Retrieved included detail records | 496 / 496 |
| Integration solutions checked in Chinese and English | 4 / 4 |
| Additional guide-referenced APIs with readable details | 4 |
| Guide-referenced API with empty public detail | 1 |
| Named operation models, including supplements | 500 |
| Documented HTTP operations, including supplements | 920 |
| Official SDK request classes matched by exact API name, including supplements | 500 / 500 |
| Business request/response tree nodes compared, including supplements | 12,898 |
| Non-empty contract default values preserved | 59 |
| Binary fields represented with original byte[] type metadata | 9 |
| Missing or extra included catalog API names | 0 |

The recursive comparison checks field names, types, array elements, and requiredness. Original request, response, common-parameter, error and example metadata is retained under `x-aliexpress-reference`; sensitive sample values and SDK sample code values are redacted. Complex business schemas are definitions, not an assertion that object fields are transmitted as a JSON HTTP body. Response definitions describe business fields; the official sample envelope is kept separately as a redacted shape.

## Review corrections

The review found and corrected two conversion problems: 59 non-empty `defaultValue` entries had been unnecessarily replaced as sample values, and nine binary `byte[]` fields had been expressed as arrays of strings. Defaults are now preserved as source metadata. Binary business fields now use a string/binary schema with the original source type and an explicit wire-encoding note. The original 496 catalog records remain present; their names, methods, and source paths were not removed.

The live category response was fetched again and compared as category ID + API name/path + method sets: no additions, removals or method changes were found. Its four `solutionDocs` entries were missing from navigation and are now linked in [integration solutions](integration-solutions.md). The Chinese and English guide content and API hyperlinks were checked together; [guide-reference coverage](guide-reference-manifest.md) records every API reference and its outcome.

Four references absent from the main category list had readable detail records and matching official SDK request classes, and were added as supplemental models:

- `aliexpress.solution.batch.product.price.update`
- `aliexpress.solution.product.edit`
- `aliexpress.solution.product.post`
- `aliexpress.category.redefining.getchildrenpostcategorybyid`

One reference, `aliexpress.offer.redefining.getcanusedproductbysizetemplateid`, returned `success=true` with an empty `apiList`. Its contract, lifecycle and availability cannot be established from that response. It is retained as a source gap rather than a generated model. The supplemental modules do not imply current app permissions or working production access.

## Upstream field contradictions

Three source nodes declare `String` while also supplying nested child fields. The generated schema preserves the child structure as an object and records both the original type and the unresolved contradiction in `x-aliexpress-original-type` and `x-aliexpress-source-type-conflict`. This is not a correction to the official contract.

| API | Business response field |
|---|---|
| `aliexpress.product.customize.font.query` | `result.model` |
| `aliexpress.local.service.seller.self.hscode.query` | `result.seller_search_tax_rate_value_dtolist.cur_country_tax_rate_level` |
| `aliexpress.local.service.seller.self.hscode.query` | `result.seller_search_tax_rate_value_dtolist.tax_rate_level_dolist` |

## Validation boundary

JSON/Swagger validity, naming, unique operationIds, module and manifest links are local structural checks. They do not prove current application permissions, merchant authorization, live request serialization, production response envelopes or successful API calls. The newer `openservice.aliexpress.com` directory request timed out in this session; its availability and differences from the accessible official catalog are not established. The frozen source snapshot remains the collection boundary.
