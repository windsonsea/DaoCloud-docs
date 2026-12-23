# Billing Center Release Notes

This page lists the release notes for Billing Center to help you understand the evolution path and feature changes of each version.

## 2026-11-30

### v0.20.0

!!! warning "Upgrade Notice"

    Upgrade Compute Management to v0.19.0 before upgrading Billing Center to v0.20.0. If upgrading both components together, suspend subscription-based startup until both components are ready to prevent instances from starting despite failed renewal payments. See [Upgrade Notes](https://docs.daocloud.io/en/dce/dce-rn/20261130/#upgrade-notes).

- **New** Sub-account credit limits now include vouchers: when a sub-account with credit limits enabled makes a purchase, the amount offset by vouchers also counts toward the limit, and bills paid entirely with vouchers are counted as well. When the limit becomes negative, an arrears notification is sent to the sub-account.
- **New** Sub-account limits are validated first when placing an order; if both the sub-account limit and the primary account balance are insufficient, `INSUFFICIENT_BALANCE_AND_VIRTUAL_BALANCE` is returned.
- **New** The `UserState` API adds the `is_virtual` and `virtual_amount` fields; for a sub-account with credit limits enabled, the returned `amount` no longer exceeds the remaining limit.
- **New** When a sub-account queries voucher statistics, the primary account's vouchers are returned.
- **New** The operations console SKU list API (`GET /products/sku-infos`) supports search by SKU ID and model name, and filtering by listing status.
- **New** The Helm Chart supports `global.existingSecret`, allowing the database DSN and RabbitMQ address to be read from an existing Secret, so sensitive configuration does not need to be stored in Git during GitOps (Argo CD) deployments.
- **Optimized** When activating vouchers under a voucher group in the operations console, the activation quantity is no longer restricted.
- **Fixed** An issue where annual/monthly subscription and cash-only SKUs incorrectly counted vouchers during balance validation. When cash is insufficient, placing an order returns an insufficient balance error, and auto-renewal sends a renewal failure notification.
- **Fixed** An issue where a voucher with an amount of 0.001 CNY was displayed as 0.00 CNY in the list.
- **Fixed** An incorrect parameter when filtering the discount rule list by status.
- **Fixed** An issue where the pitstop image in the Helm Chart did not follow `global.imageRegistry`, causing pull failures during offline installation.

## 2026-11-06

### v0.19.0

- **New** The order management list API, with adjusted authentication for the order detail API.
- **New** The operations console transaction query and export APIs.
- **New** Consumption record APIs: consumption summaries for primary and standalone accounts, sub-account consumption, per-user consumption breakdowns, and active users (sortable by consumption amount or active days).
- **New** Consumption statistics APIs: platform-wide consumption and active user count by hour, day, week, month, and year.
- **New** Support for exporting platform consumption details and user consumption summaries to Excel files.
- **New** Billing cycle records include runtime information about Compute Management instances.
- **New** The `UserState` API adds the `cash_amount` field, returning the available cash balance excluding vouchers.
- **New** Voucher groups add a type field and detail API; the voucher list supports filtering by group type (ungrouped vouchers are treated as platform vouchers), and the group list supports filtering by activation status.
- **New** The operations console SKU batch query API (`POST /products/sku-infos/query`) supports filtering by multiple products and regions, and SKU list items add the `product` field.
- **New** Vouchers can be restricted to specific regions and products.
- **Optimized** The pitstop in the operations console is renamed to **Product Management**.
- **Fixed** An issue where the unit for pay-as-you-go local disks was displayed incorrectly, showing daily billing as hourly billing.
- **Upgraded** The Product Management frontend (pitstop) to v0.2.0.
