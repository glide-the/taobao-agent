# Verified electronic-voucher flow

Evidence date: 2026-08-19. Status: one authenticated live redemption library was created, associated with a one-store library, selected on a product form, and verified after successful publication.

## Entry and routes

- Library list: `https://ma.taobao.com/pkg/eticket.htm#/index`
- New library: `#/add`
- Existing library view/edit: `#/edit?id=<library-id>`

The page uses hash routing. Confirm the active hash after navigation and re-snapshot the page after route changes.

## Observed create form

- 核销库名: observed input `input[name="packageName"]`.
- 发码码商: `淘宝` was selected in the verified flow.
- 核销放行: `淘宝` was selected in the verified flow.
- 关联门店库: yes/no radio; observed “是” locator `#connectionStore`.
- 门店库 selector: button labeled `请选择要关联的门店库`.
- 子账号核销: support/not-support radio; this is a policy decision, not a universal default.
- 备注: observed textarea `textarea[ng-model="addPackage.memo"]`.
- Final action: button `创建`.

## Store-library dialog

The modal showed columns for store-library name, store count, and memo. It explicitly warned that empty store libraries cannot be selected. Select the exact intended row and verify the create form displays `已选：<门店库名称>`.

If a new store library is required, the observed dialog linked to `//place.taobao.com/storegroup/list.htm?bizType=40`; use `$taobao-shop-create-store` instead of mixing store creation into this flow.

## Verification

After creation, require a row in `#/index` with the expected library name. Inspect:

- whether a store library is associated;
- settlement mode;
- subaccount-redemption setting;
- memo;
- `查看` or `编辑` URL containing the assigned library ID.

On the product form, select the intended entry and verify both the visible library name and the hidden package value. In the observed interface, selectable entries used `a.j_item` and encoded `id=<library-id>` inside `data-dataset`; prefer exact library ID plus name over position.

## Known failures

- The modal refuses an empty store library.
- A store with incomplete fields can be unable to redeem or settle even if it appears in the library.
- The product draft may not show a newly created library until its section or page is refreshed.
- Selecting by row position can choose the wrong library; use exact name and ID.
- Creating the library is not proof that the product uses it; verify the product field separately.
- Hash-route changes can leave stale locators; re-snapshot after navigation.
