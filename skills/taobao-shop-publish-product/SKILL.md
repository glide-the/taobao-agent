---
name: taobao-shop-publish-product
description: Prepare, fill, preflight, submit, and verify a Taobao product listing through the current product-publishing interface. Use when Codex must choose a category, map a product brief to Taobao fields, configure price, inventory, delivery or electronic-voucher settings, upload and crop main images, complete product details, resolve validation errors, publish or stage a listing, and verify the success page and live item.
---

# Taobao Shop Publish Product

Handle one product listing from structured brief to verified result. Do not create merchant stores or electronic-voucher libraries inside this skill; hand missing prerequisites to `$taobao-shop-create-store` and `$taobao-shop-create-eticket`.

## Workflow

1. Use the authorized Chrome controller, confirm the seller account, and open `https://item.upload.taobao.com/sell/ai/category.htm`. Re-inspect the live UI because category routing and required fields can change.
2. Build a listing brief before filling the page. Read [references/listing-checklist.md](references/listing-checklist.md) for required facts, claim boundaries, personal-data handling, and delivery-mode decisions.
3. Select the most accurate current category from the product's actual deliverable. Do not disguise a virtual service as physical logistics or select a qualification-gated category merely to bypass validation.
4. Fill stable factual fields first: title, brand status, attributes, service content, price, inventory, delivery timing, and buyer notice. Never invent qualifications, trademark ownership, learning access, physical location, refund entitlement, inventory, or delivery capability.
5. Configure the extraction/delivery method that matches the real fulfillment. If the page requires electronic trading credentials, confirm a selectable redemption library. Use `$taobao-shop-create-eticket` when it is missing; that skill may in turn require `$taobao-shop-create-store`.
6. Upload the main image and inspect every crop window. Read [references/verified-browser-patterns.md](references/verified-browser-patterns.md) before operating the current image picker. Use `$chrome-file-upload-patterns` for local file-chooser or picker classification.
7. Fill the product detail, payment/inventory behavior, after-sales settings, and listing time. Select only promises the seller can actually perform. Preserve platform-enforced options but do not claim they were voluntarily chosen.
8. Run page validation or preflight. Resolve each visible error from real data; stop for prohibited-category warnings, missing qualifications, identity/security verification, or a conflict between the listing and actual delivery.
9. Distinguish draft/save/stage actions from final publication. Submit immediately only when the current task authorizes it; otherwise stop at the requested review boundary.
10. Verify `商品提交成功` and the success URL, then open the live item page and check title, price, inventory/availability, main image framing, key attributes, delivery/electronic-voucher terms, and product-detail content. A click or navigation event alone is not success.
11. Record a sanitized result: item ID, URL, publish state, verified fields, warnings, and timestamp. Exclude credentials, security factors, private contact data, and unnecessary personal details.

## Safety

- Stop for CAPTCHA, SMS, QR scan, face verification, account mismatch, payment authentication, or qualification upload and leave those actions to the user on the official page.
- Do not promise exposure, sales, interview, employment, ranking, or other results the seller cannot guarantee.
- Do not sell or redistribute third-party code or assets without rights; describe the seller's real deliverable.
- Treat current platform validation and policy notices as authoritative over recorded examples.
