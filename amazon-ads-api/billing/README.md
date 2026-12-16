---
title: Billing
description: "Amazon Ads Billing API (v3.0) for advertising invoices, invoice summaries, billing statements, billing profiles, billing status/notifications, documents, and payment agreements/methods."
---

# API List

## Invoices & Statements
- [getAdvertiserInvoices](operations/getAdvertiserInvoices.json) (GET /invoices)：Get invoices for advertiser (invoice headers and summary metadata).
- [getInvoice](operations/getInvoice.json) (GET /invoices/{invoiceId})：Get invoice data by invoice ID, including `invoiceLines`, campaign/portfolio charge breakdowns, and tax details.
- [GetBillingInvoiceSummaries](operations/GetBillingInvoiceSummaries.json) (POST /invoiceSummaries/list)：Lists the billing invoice summaries in a global ads account per search and aggregation parameters.
- [PayInvoices](operations/PayInvoices.json) (POST /billing/invoices/pay)：Executes payment on a set of or all of an advertiser's open invoices.
- [CreateBillingStatement](operations/CreateBillingStatement.json) (POST /billingStatements)：Request billing statement generation for an Advertising account.
- [GetBillingStatement](operations/GetBillingStatement.json) (GET /billingStatements/{billingStatementRequestId})：Fetch the latest status of a billing statement creation request and download link when available.
- [GetDocument](operations/GetDocument.json) (GET /billing/documents/{documentId})：Gets billing document(s) by document ID.

## Billing Status & Notifications
- [bulkGetBillingStatus](operations/bulkGetBillingStatus.json) (POST /billing/statuses)：Get the billing status for a list of advertising accounts.
- [bulkGetBillingNotifications](operations/bulkGetBillingNotifications.json) (POST /billing/notifications)：Get the billing notifications for a list of advertising accounts.

## Billing Profiles
- [GetBillingProfiles](operations/GetBillingProfiles.json) (POST /billingProfiles/list)：Fetches billing profiles present under the global account.
- [CreateBillingProfiles](operations/CreateBillingProfiles.json) (POST /billingProfiles)：Create one or more billing profiles.
- [UpdateBillingProfiles](operations/UpdateBillingProfiles.json) (PUT /billingProfiles)：Update one or more billing profiles.
- [ApplyBillingProfile](operations/ApplyBillingProfile.json) (POST /billingProfileUsages)：Link one or more countries with a billing profile.
- [GetBillingProfileUsages](operations/GetBillingProfileUsages.json) (POST /billingProfileUsages/list)：Lists the billing profiles linked to each country of a global ads account.
- [GetBillingProfileAgreementContent](operations/GetBillingProfileAgreementContent.json) (GET /billingProfileAgreementContents/{billingProfileAgreementContentId})：Fetch agreement contents related to billing profiles.

## Payment Agreements, Methods & Profiles
- [GetPaymentAgreements](operations/GetPaymentAgreements.json) (POST /billing/paymentAgreements/list)：Gets current payment agreements for a customer.
- [CreatePaymentAgreements](operations/CreatePaymentAgreements.json) (POST /billing/paymentAgreements)：Creates or updates payment agreements.
- [GetCustomerPaymentMethods](operations/GetCustomerPaymentMethods.json) (POST /billing/paymentMethods/list)：Retrieves eligible payment methods for a customer.
- [CreatePaymentProfiles](operations/CreatePaymentProfiles.json) (POST /billing/paymentProfiles)：Creates or updates payment profiles.

## 适用边界

- 本分组对应 **Amazon Ads 广告账单与广告发票**（`AdvertisingBilling_prod_3p.json` v3.0），用于查询广告扣费发票、活动/组合级明细及账单状态；**不等同于** `amazon-sp-api/invoices-api`（后者仅用于卖家订单税务发票 `/tax/invoices/2024-06-19/...`）。
- 不同操作要求的 `Content-Type` / `Accept` 媒体类型（如 `application/vnd.bulkgetbillingstatusrequestbody.v1+json`、`application/vnd.createbillingstatementsrequest.v1+json` 等）以及 `Amazon-Advertising-API-Scope` / `Amazon-Ads-AccountId` 请求头存在差异，调用前请以各 operation JSON 为准。
