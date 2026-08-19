# Verified Taobao store-creation flow

Evidence date: 2026-08-19. Status: one authenticated live store creation completed and verified in the list. Re-inspect the current page because Taobao can change labels and structure.

## Entry points

- Store list/add entry: `https://place.taobao.com/store/myAddStoreList.htm`
- Observed single-add route after category selection: `/store/storeSingleAdd.htm`

## Observed category and required data

The verified tutorial/service example selected `科教文化服务 > 培训机构`. This is evidence, not a universal default; choose the category matching the seller's real service.

The live form showed these required groups:

- 门店名称: public main name; branch name was optional.
- 门店地址: real province/city/district plus detailed service address.
- 门店主图: publicly displayable image the seller may use.
- 门店电话: public customer-service number.
- 营业时间: actual consultation or service hours.
- 门店库: select or create the intended store-library grouping.

Optional or conditional groups included brand, registration number, Alipay account, electronic-voucher information, internal code, email, introduction, and pickup notes. Do not fill conditional identity, registration, or payment fields without real owner data and a current platform requirement.

## Verified image-upload pattern

Classify the control as `hidden-input-wrapped-trigger`.

- Preferred trigger: the outer accessible link named `Choose File`.
- Diagnostic input: `input[type="file"][name="image"]`.
- Observed accept value: `.gif,.jpg,.png,.jpeg,.bmp,.tiff`.
- Observed multiplicity: one file.

Start the `filechooser` wait before clicking the outer link, then call `chooser.setFiles()` with an authorized absolute path. Do not click the nested button or hidden input first.

Staging proof:

- image actions show `查看` and `删除`;
- hidden `input[name=pic]` becomes non-empty.

## Submission proof

Use all available evidence:

1. The form reports `提交成功`.
2. The store list contains the intended store row.
3. The row shows the expected public details, `门店主图`, and a platform store ID.
4. The association count or store-library view confirms the intended grouping when applicable.

## Known failures

- Clicking `input[type=file][name=image]` directly can time out without a chooser.
- Clicking the inner `Choose File` button can time out; the actionable element was the outer link with the same accessible name.
- Local upload can fail until the authorized Chrome extension has file-URL access.
- A similarly named store is not sufficient deduplication; compare address, phone, and platform ID.
- Do not choose an empty or fabricated store merely to satisfy an electronic-voucher requirement.

## Feishu checklist fields

When blocked on owner input, request only: real display name, real public service address, public customer-service phone, real business hours, authorized main image, intended store-library name, and any category/qualification choice the owner can substantiate. State that passwords, verification codes, identity documents, bank details, and payment credentials must stay on the official Taobao page.
