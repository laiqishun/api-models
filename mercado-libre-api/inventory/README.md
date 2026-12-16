---
title: 美客多 库存与履约 API
description: "美客多 库存与履约 operation 文档。"
---

# API List

- [创建入库](operations/post-marketplace-fbm-inbounds.json) (POST /marketplace/fbm/inbounds)
- [获取流程状态](operations/get-marketplace-fbm-inbounds-process-process-id.json) (GET /marketplace/fbm/inbounds/process/{process_id})
- [获取补货订单 · 查询 /marketplace/fbm/orders](operations/get-marketplace-fbm-orders.json) (GET /marketplace/fbm/orders)
- [查询补货建议](operations/get-marketplace-fbm-user-products-user-product-id-replenishment.json) (GET /marketplace/fbm/user-products/{user_product_id}/replenishment)
- [查看不可用库存详情](operations/get-marketplace-inventories-inventory-id-stock-fulfillment.json) (GET /marketplace/inventories/{inventory_id}/stock/fulfillment)
- [Fulfillment stock · 查询 /marketplace/stock/fulfillment/operations/{operation_id}](operations/get-marketplace-stock-fulfillment-operations-operation-id.json) (GET /marketplace/stock/fulfillment/operations/{operation_id})
- [搜索库存操作](operations/get-marketplace-stock-fulfillment-operations-search.json) (GET /marketplace/stock/fulfillment/operations/search)
- [查询履约仓库存](operations/get-inventories-inventory-id-stock-fulfillment.json) (GET /inventories/{inventory_id}/stock/fulfillment)
- [搜索履约仓库存变动](operations/get-stock-fulfillment-operations-search.json) (GET /stock/fulfillment/operations/search)
- [查询履约仓库存变动详情](operations/get-stock-fulfillment-operations-operation-id.json) (GET /stock/fulfillment/operations/{operation_id})
- [查询商品分仓库存](operations/get-user-products-user-product-id-stock.json) (GET /user-products/{user_product_id}/stock)
- [查询履约仓补货建议](operations/get-marketplace-fbm-sellers-seller-id-user-products-replenishment.json) (GET /marketplace/fbm/sellers/{seller_id}/user-products/replenishment)
- [更新卖家仓库库存](operations/put-user-products-user-product-id-stock-type-seller-warehouse.json) (PUT /user-products/{user_product_id}/stock/type/seller_warehouse)
- [更新卖家地址库存](operations/put-user-products-user-product-id-stock-type-selling-address.json) (PUT /user-products/{user_product_id}/stock/type/selling_address)
