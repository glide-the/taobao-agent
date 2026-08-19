# Verified Taobao publishing patterns

Evidence date: 2026-08-19. Status: one authenticated tutorial/service listing was published, reached the success page, scored 100/100 in the displayed checks, and loaded on the live item page. Treat the values as evidence, not defaults for other products.

## Routes and electronic-voucher section

- Category entry: `https://item.upload.taobao.com/sell/ai/category.htm`
- Observed product editor route: `/sell/v2/publish.htm`
- Observed success route: `/sell/v2/success.htm`

The verified form exposed `电子兑换券`, validity choices, refund/appointment attributes, and a required redemption-library field. A successful configuration visibly showed the selected library name. Use `$taobao-shop-create-eticket` when the intended library is absent.

## Verified 1:1 main-image picker

The first required image slot was selected from Taobao's remote material library rather than a native file chooser.

- Main-image slots: `#sell-field-images .empty-container`.
- Picker frame: `iframe[src*="sucai.wangpu.taobao.com/select.htm"]`.
- Observed asset trigger inside the frame: `.item.pic .cover.list-item`.
- Crop save control: `.btn.btn-blue`.
- Observed accepted extensions: `jpg,bmp,gif,heic,png,jpeg`.

Count slots and confirm order before clicking the first required slot. Enter the visible picker iframe, select the exact intended asset, inspect the crop, save, and then verify the editor contains one `.sell-o-image-item.has-url img.image-item` in the intended slot.

## Crop handling

The observed Jcrop dialog defaulted a 1500×1500 source to a centered 750×750 selection and cut off surrounding text/artwork. Filling width and height textboxes could reset to 750. Dragging the northwest and southeast crop handles to the image bounds was verified.

Do not accept the default crop without inspection. For a full square selection, the resulting selected-image URL did not contain the central crop suffix observed on partial selections. Prefer visual confirmation plus staged-image inspection over URL heuristics alone.

## Known failures

- Waiting for a native `filechooser` after clicking the main slot times out because this path opens the cloud material picker.
- Clicking an already staged main image opens a preview, not the picker; use the image's replace/remove tools when correction is required.
- A crop save event is not publication proof.
- Newly created redemption libraries may require a page/section refresh before appearing.
- Selecting a library or asset by position can choose stale data; use exact visible identity and stable ID when available.

## Submission verification

Require all applicable levels:

1. The page navigates to `/sell/v2/success.htm` and shows `商品提交成功`.
2. Capture the assigned item ID or live-item link.
3. Open the live item and confirm title, price, primary image framing, attributes, and delivery/electronic-voucher terms.
4. Record displayed quality/preflight scores as observations only; do not treat them as policy approval or a permanent guarantee.
