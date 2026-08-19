---
name: taobao-shop-create-eticket
description: Create, associate, and verify a Taobao electronic-voucher redemption library. Use when a listing selects 电子交易凭证 or 电子兑换券, the 核销门店库 field is required or empty, a non-empty merchant store library must be associated, the voucher library must become selectable on the product form, or Codex must troubleshoot the Taobao `ma.taobao.com/pkg/eticket.htm` flow.
---

# Taobao Shop Create Eticket

Create only the electronic-voucher redemption library and its store-library association. Use `$taobao-shop-create-store` if no suitable non-empty store library exists. Leave product fields and final publication to `$taobao-shop-publish-product`.

## Workflow

1. Confirm the authenticated Taobao account and open `https://ma.taobao.com/pkg/eticket.htm#/index` with the authorized Chrome controller. Inspect the live route and current list.
2. Search existing redemption libraries before creating one. Reuse only an exact intended library whose store association and policy match the listing.
3. Require a real, non-empty store library before choosing “关联门店库：是”. If the selection dialog has no suitable non-empty row, stop and use `$taobao-shop-create-store`.
4. Open `+新增库`, then fill the library name, store association, memo, and any currently required options. Read [references/verified-flow.md](references/verified-flow.md) for observed labels, locators, defaults, and failure modes.
5. Treat issuer, redemption release, subaccount redemption, sharing, settlement, and refund behavior as business-policy decisions. Preserve safe current defaults only when consistent with the user's task; do not broaden permissions or promise refund/appointment behavior without authorization.
6. Select the intended store library by its exact name and verify the page shows `已选`. Reconfirm that its store count is greater than zero.
7. Create only when the task authorizes the mutation. Stop for account mismatch, security verification, qualification prompts, or ambiguous policy settings.
8. Verify the new row in the redemption-library list. Capture the assigned library ID from the `查看` or `编辑` link and confirm the association, settlement mode, subaccount setting, and memo displayed in the row.
9. Return to the product form, refresh the electronic-voucher section if needed, select the library by exact name or ID, and verify the product's hidden value and visible label agree.

## Safety

- Never associate a fabricated store or empty store library.
- Do not infer refund, appointment, settlement, or subaccount policies from a prior listing.
- Keep store contact details, identities, credentials, and security factors out of reusable skill artifacts.
- Treat current Taobao validation and official-page warnings as authoritative.
