---
title: TikTok Shop Full Service API
description: "TikTok Shop Fully Managed (FullService) application scopes and API models."
---

# TikTok Shop Full Service API

紫鸟数智-FullService 的 56 个已核实接口，按应用权限范围排列。43 个专属接口在本目录，13 个共用接口链接到已有 Swagger。每个专属接口的 `x-tiktok-source.officialPage` 指向白皮书的对应章节。

## FS Order & Fulfillment Management（13）

自发货订单履约见现行白皮书 §4.5，适用于本地托管商家。

- [Get Authorized Shops](../authorization/operations/get-authorized-shops-202309.json) (GET /authorization/202309/shops)
- [Get Order List](../orders/operations/get-order-list-202309.json) (POST /order/202309/orders/search)
- [Get Order Detail](../orders/operations/get-order-detail-202507.json) (GET /order/202507/orders)
- [Get Order Split Attributes](../fulfillment/operations/get-order-split-attributes-202309.json) (GET /fulfillment/202309/orders/split_attributes)
- [Split Orders（后台名称 Confirm Order Split）](../fulfillment/operations/split-orders-202309.json) (POST /fulfillment/202309/orders/{order_id}/split)
- [Ship Package](../fulfillment/operations/ship-package-202309.json) (POST /fulfillment/202309/packages/{package_id}/ship)
- [Batch Ship Packages](../fulfillment/operations/batch-ship-packages-202309.json) (POST /fulfillment/202309/packages/ship)
- [Mark Package As Shipped](../fulfillment/operations/mark-package-as-shipped-202309.json) (POST /fulfillment/202309/orders/{order_id}/packages)
- [Create Packages](../fulfillment/operations/create-packages-202512.json) (POST /fulfillment/202512/packages)
- [Get Package Shipping Document](../fulfillment/operations/get-package-shipping-document-202309.json) (GET /fulfillment/202309/packages/{package_id}/shipping_documents)
- [Get Package Detail](../fulfillment/operations/get-package-detail-202309.json) (GET /fulfillment/202309/packages/{package_id})
- [Update Package Shipping Info](../fulfillment/operations/update-package-shipping-info-202309.json) (POST /fulfillment/202309/packages/{package_id}/shipping_info/update)
- [Get Shipping Providers](../logistics/operations/get-shipping-providers-202309.json) (GET /logistics/202309/delivery_options/{delivery_option_id}/shipping_providers)

## 商品管理（18）

- [GS Full Service Search Categories](operations/gs-full-service-search-categories-202405.json) (POST /gs_full_service_commodity/202405/beta/categories/search) — 商品类目查询
- [GS Full Service Get attributes](operations/gs-full-service-get-attributes-202507.json) (GET /gs_full_service_commodity/202507/beta/categories/{category_id}/attributes) — 商品类目属性查询
- [GS Full Service Get Category information](operations/gs-full-service-get-category-information-202405.json) (GET /gs_full_service_commodity/202405/beta/categories/{category_id}) — 类目信息详情查询
- [GS Full Service Get Brands](operations/gs-full-service-get-brands-202405.json) (GET /gs_full_service_commodity/202405/beta/brands) — 商家商品品牌查询
- [GS Full Service Get Certifications](operations/gs-full-service-get-certifications-202507.json) (GET /gs_full_service_commodity/202507/beta/categories/{category_id}/certifications) — 商品类目资质查询
- [GS Create Product v2](operations/gs-create-product-v2-202604.json) (POST /gs_full_service_commodity/202604/beta/products) — 商品发布（推款）
- [GS: Get grading templates config V2](operations/gs-get-grading-templates-config-v2-202406.json) (GET /gs_full_service_commodity/202406/beta/grading_templates) — 尺码表模版查询
- [GS: Image Upload V2](operations/gs-image-upload-v2-202406.json) (POST /gs_full_service_commodity/202406/beta/images/upload) — 图片上传
- [GS：Qualification file upload](operations/gs-qualification-file-upload-202405.json) (POST /gs_full_service_commodity/202405/beta/certification_files/upload) — 资质文件上传
- [GS: Video Upload](operations/gs-video-upload-202405.json) (POST /gs_full_service_commodity/202405/beta/videos/upload) — 视频上传接口
- [GS: Product image upload requirements query](operations/gs-product-image-upload-requirements-query-202405.json) (GET /gs_full_service_commodity/202405/beta/categories/{category_id}/image_upload_requirements) — 商品图片上传要求查询接口
- [Get Size Groups](operations/get-size-groups-202408.json) (GET /gs_full_service_commodity/202408/size_groups) — 查询商品类目尺码组和尺码表接口
- [GS: Query SKUs and the approval status of SKUs V2](operations/gs-query-skus-and-the-approval-status-of-skus-v2-202504.json) (POST /gs_full_service_commodity/202504/beta/products/search) — 商品列表查询接口
- [GS List Supplier Manufacturer](operations/gs-list-supplier-manufacturer-202508.json) (GET /gs_full_service_commodity/202508/supplier_manufacturers) — 制造商信息查询接口
- [GS Get Supplier RP](operations/gs-get-supplier-rp-202508.json) (GET /gs_full_service_commodity/202508/supplier_rps) — 欧盟责任人（RP）信息查询接口
- [GS Calculate Product AuditInfo](operations/gs-calculate-product-auditinfo-202508.json) (POST /gs_full_service_commodity/202508/calculate_audit_info) — 商品可发布国家查询接口
- [Global Selling Get Supplier Addresses](operations/global-selling-get-supplier-addresses-202407.json) (GET /gs_full_service_commodity/202407/supplier_addresses) — 商家地址列表查询
- [GS: Get size groups config V2](operations/gs-get-size-groups-config-v2-202406.json) (GET /gs_full_service_commodity/202406/beta/size_groups) — 历史版本 · 查询商品类目尺码组和尺码表接口

## 备货履约（21）

- [Global Selling Search Stockup Orders](operations/global-selling-search-stockup-orders-202407.json) (POST /gs_full_service_shipment/202407/stockup_orders/search) — 备货订单列表查询
- [GS Create Delivery Order](operations/gs-create-delivery-order-202405.json) (POST /gs_full_service_shipment/202405/beta/delivery_orders) — 创建送货单
- [Global Selling Search Delivery Orders](operations/global-selling-search-delivery-orders-202407.json) (POST /gs_full_service_shipment/202407/delivery_orders/search) — 送货单列表查询
- [GS Get Delivery-Order Print Document](operations/gs-get-delivery-order-print-document-202405.json) (GET /gs_full_service_shipment/202405/beta/delivery_orders/documents) — 打印（获取）送货单
- [GS Get SKU Print Document](operations/gs-get-sku-print-document-202503.json) (POST /gs_full_service_shipment/202503/delivery_orders/sku_documents/generate) — 打印（获取）SKU信息
- [Global Selling Search Available Shipping Providers](operations/global-selling-search-available-shipping-providers-202410.json) (POST /gs_full_service_shipment/202410/shipping_providers/search) — 可用物流商与预约日期查询
- [Global Selling Reserve Shipment](operations/global-selling-reserve-shipment-202410.json) (POST /gs_full_service_shipment/202410/delivery_orders/reserve_ship) — 预约发货
- [Global Selling Query Logistics Orders](operations/global-selling-query-logistics-orders-202407.json) (GET /gs_full_service_shipment/202407/logistics_orders) — 物流单列表查询
- [GS Get Logistics Waybills Print Document](operations/gs-get-logistics-waybills-print-document-202405.json) (GET /gs_full_service_shipment/202405/beta/waybills) — 打印（获取）物流面单
- [GS Confirm Delivery](operations/gs-confirm-delivery-202405.json) (POST /gs_full_service_shipment/202405/beta/delivery_orders/confirm) — 确认发货（商家自配时需要）
- [Global Selling Cancel Shipment](operations/global-selling-cancel-shipment-202407.json) (POST /gs_full_service_shipment/202407/logistics_orders/cancel_ship) — 取消物流单（“平台物流”可调用）
- [Global Selling Search Abnormal Orders](operations/global-selling-search-abnormal-orders-202407.json) (POST /gs_full_service_shipment/202407/abnormal_orders/search) — 异常列表查询
- [Global Selling Get Quality Documents](operations/global-selling-get-quality-documents-202407.json) (GET /gs_full_service_shipment/202407/quality_documents) — 质检报告查询
- [Global Selling Search Return Orders](operations/global-selling-search-return-orders-202407.json) (POST /gs_full_service_shipment/202407/return_orders/search) — 退货单列表查询
- [Global Selling Confirm Stockup Order](operations/global-selling-confirm-stockup-order-202409.json) (POST /gs_full_service_shipment/202409/stockup_orders/confirm) — 备货订单审核
- [GS Get Supplier Warehouses](operations/gs-get-supplier-warehouses-202604.json) (GET /gs_full_service_shipment/202604/supplier_warehouses) — 本地托管商家仓查询
- [GS Search Stockup Orders](operations/gs-search-stockup-orders-202405.json) (POST /gs_full_service_shipment/202405/beta/stockup_orders/search) — 历史版本 · 备货订单列表查询
- [GS Search Delivery Orders](operations/gs-search-delivery-orders-202405.json) (POST /gs_full_service_shipment/202405/beta/delivery_orders/search) — 历史版本 · 送货单列表查询
- [GS Search Available Shipping Providers](operations/gs-search-available-shipping-providers-202405.json) (POST /gs_full_service_shipment/202405/beta/shipping_providers/search) — 历史版本 · 可用物流商与预约日期查询
- [GS Reserve Shipping](operations/gs-reserve-shipping-202405.json) (POST /gs_full_service_shipment/202405/beta/delivery_orders/reserve_ship) — 历史版本 · 预约发货
- [GS Query Delivery Batchs](operations/gs-query-delivery-batchs-202405.json) (GET /gs_full_service_shipment/202405/beta/delivery_orders/delivery_batchs) — 历史版本 · 物流单列表查询

## 库存管理（4）

- [GS FullService Query Virtual Inventory](operations/gs-fullservice-query-virtual-inventory-202405.json) (POST /gs_full_service_inventory/202405/beta/virtual_inventory/query) — 查询虚拟库存（仅for全托管 JIT模式）
- [GS FullService Update Virtual Inventory](operations/gs-fullservice-update-virtual-inventory-202405.json) (POST /gs_full_service_inventory/202405/beta/virtual_inventory/update) — 修改虚拟库存  （仅for全托管 JIT模式）
- [GS FullService Query Seller Warehouse Inventory](operations/gs-fullservice-query-seller-warehouse-inventory-202606.json) (POST /gs_full_service_inventory/202606/seller_warehouse_inventories/query) — 商家仓库存查询（仅for本地托管）
- [GS FullService Update Seller Warehouse Inventory](operations/gs-fullservice-update-seller-warehouse-inventory-202606.json) (POST /gs_full_service_inventory/202606/seller_warehouse_inventories/update) — 商家仓库存修改（仅for本地托管）

## 文档口径

[现行白皮书](https://bytedance.sg.larkoffice.com/docx/HX3BdvXDwoJy4txTem9ldn42gkh) · [历史白皮书](https://bytedance.sg.larkoffice.com/docx/H5gEdXAsaoA8pjxHhz1lf5psgaf)

接口版本取自官方路径。字段表与示例有出入时按字段表建模；历史接口中声明为标量但逐项定义了子字段的值按对象建模，并用 `x-tiktok-source-type` 保留原类型。

## Product Image Translation

该权限已生效，核对时后台列出 0 个 API。
