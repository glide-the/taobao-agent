---
name: taobao-shop-create-store
description: Create and verify a Taobao merchant-center store and store library for electronic-voucher redemption. Use when a Taobao listing requires a 核销门店库, the merchant-center store list is empty, a real service location must be added, a store image upload fails, or Codex must prepare a non-sensitive owner-information checklist before continuing the Taobao publishing flow.
---

# Taobao Shop Create Store

Create only the merchant-center store resources. Hand electronic-voucher library creation to `$taobao-shop-create-eticket` and product publication to `$taobao-shop-publish-product`.

## Workflow

1. Use the Chrome controller authorized for the task and confirm the authenticated Taobao account. Open `https://place.taobao.com/store/myAddStoreList.htm` and inspect the live page before relying on recorded locators.
2. Check existing stores and store libraries first. Reuse an exact intended match; do not create a duplicate from a similar name alone.
3. Collect only real, owner-approved public business data: store name, service address, public phone, business hours, authorized image, and store-library name. Never invent a storefront, address, phone, registration number, qualification, or business scope.
4. If required owner data is missing, create a Feishu checklist when Feishu access is available and the user's workflow requests it. Include only the missing non-secret fields. Exclude passwords, SMS codes, identity-document images, bank data, and payment credentials; require those to be entered by the user only on an official Taobao page.
5. Select the category that matches the real service. Read [references/verified-flow.md](references/verified-flow.md) for the observed category dialog, fields, image-upload control, and confidence boundaries.
6. Fill the form and upload the authorized store image. For file-chooser handling, follow `$chrome-file-upload-patterns`; verify the staged image before submitting.
7. Submit only when the current task authorizes store creation and all displayed data has been checked. Stop for CAPTCHA, SMS, scan, face verification, qualification requests, or account mismatch and leave those actions to the user.
8. Verify success in the store list. Require the expected store name, address, phone, main-image indicator, and assigned store ID. Record the target store-library association when shown; do not treat a success dialog alone as final proof.

## Handoff

After the store exists inside a non-empty store library, return its sanitized name and platform ID to the calling flow. Use `$taobao-shop-create-eticket` next when an electronic-voucher library is still missing.

## Safety

- Keep personal and security data out of logs, local profiles, and Feishu documents.
- Do not bypass Taobao verification, permission, qualification, or risk-control checks.
- Treat current page validation as authoritative because fields and category requirements can change.
- Do not delete or overwrite existing stores unless the user explicitly requests the exact target.
