# Taobao Agent

`taobao-agent` 是一组面向 Codex 的淘宝商家工作流技能与已验证经验记录，聚焦三个相互独立、可以串联的任务：

1. 创建电子凭证所需的真实核销门店；
2. 创建并关联电子凭证核销库；
3. 整理商品资料、处理图片与裁剪、预检并验证商品上架结果。

这些技能记录的是浏览器操作方法、验证信号、安全边界和已知失败模式。淘宝页面、类目要求和平台规则会变化，执行时始终以当前官方页面的提示为准。

## 技能

| 技能 | 用途 | 典型触发场景 |
| --- | --- | --- |
| [`taobao-shop-create-store`](skills/taobao-shop-create-store/SKILL.md) | 创建并验证门店及门店库 | 电子凭证要求核销门店、门店库为空、门店主图上传失败 |
| [`taobao-shop-create-eticket`](skills/taobao-shop-create-eticket/SKILL.md) | 创建电子凭证核销库并关联非空门店库 | 商品选择电子交易凭证、核销门店库必填或不可选 |
| [`taobao-shop-publish-product`](skills/taobao-shop-publish-product/SKILL.md) | 商品资料整理、图片处理、预检、提交和结果验证 | 新建商品、修复主图裁剪、处理发布校验错误 |

推荐调用顺序：

```text
taobao-shop-create-store
        ↓
taobao-shop-create-eticket
        ↓
taobao-shop-publish-product
```

如果门店和电子凭证核销库已经存在，可以直接调用商品上架技能；每个技能都会先检查现有资源，避免重复创建。

## 安装

克隆仓库：

```bash
git clone git@github.com:glide-the/taobao-agent.git
cd taobao-agent
```

将技能源码软连接到 Codex 技能目录：

```bash
mkdir -p ~/.codex/skills
ln -s "$(pwd)/skills/taobao-shop-create-store" ~/.codex/skills/taobao-shop-create-store
ln -s "$(pwd)/skills/taobao-shop-create-eticket" ~/.codex/skills/taobao-shop-create-eticket
ln -s "$(pwd)/skills/taobao-shop-publish-product" ~/.codex/skills/taobao-shop-publish-product
```

如果目标路径已经存在，请先确认其中是否有未保存的修改；不要直接覆盖普通目录。重新启动或刷新 Codex 后，技能应出现在可用技能列表中。

## 使用示例

```text
使用 $taobao-shop-create-store 创建淘宝核销门店，上传主图并验证门店列表。
```

```text
使用 $taobao-shop-create-eticket 创建电子凭证核销库，并关联已经存在的非空门店库。
```

```text
使用 $taobao-shop-publish-product 根据商品资料完成淘宝上架，检查每个图片裁剪窗口并验证线上商品页。
```

商品图片涉及本地文件选择、远程素材库、iframe 或隐藏文件控件时，可配合 `$chrome-file-upload-patterns` 使用。

## 仓库结构

```text
.
├── assets/                  # 商品主图等可复用素材
├── listing/                 # 一次真实上架流程的脱敏记录与控件档案
└── skills/
    ├── taobao-shop-create-store/
    ├── taobao-shop-create-eticket/
    └── taobao-shop-publish-product/
```

`listing/` 中的字段值和页面结构是历史证据，不是新商品的默认配置。价格、库存、有效期、类目、退款、预约、子账号核销等设置必须根据当前商品和卖家的真实承诺重新决定。

## 安全边界

- 不编造门店、地址、电话、资质、品牌、库存或交付能力。
- 密码、短信验证码、扫码、人脸验证、身份证件、银行卡和支付凭据只由用户在淘宝官方页面处理。
- 不绕过 CAPTCHA、风控、资质要求、类目限制或平台安全校验。
- 文件选择、图片暂存、表单提交和商品正式发布是不同状态，必须分别验证。
- 不承诺曝光、销量、排名、面试、Offer 或其他不可保证的结果。
- 不发布或转售没有授权的第三方代码、图片和其他受版权保护的资产。

## 已记录的关键经验

- 淘宝商户中心门店主图使用隐藏文件输入框与外层 `Choose File` 触发器。
- 电子凭证核销库不能关联空门店库，新建后需要在商品页再次验证可选状态。
- 商品主图可能进入淘宝远程素材库 iframe，而不是本地文件选择器。
- Jcrop 可能默认截取图片中央区域，保存前必须检查并调整完整裁剪范围。
- 发布成功需要同时验证 `商品提交成功` 页面和线上商品详情页。

上述流程于 2026-08-19 完成过一次真实验证。后续页面变化应作为新观察补充到对应技能，而不是无条件覆盖既有失败经验。

## 校验技能

使用 Codex `skill-creator` 中的校验脚本检查技能目录：

```bash
python3 ~/.codex/skills/.system/skill-creator/scripts/quick_validate.py skills/taobao-shop-create-store
python3 ~/.codex/skills/.system/skill-creator/scripts/quick_validate.py skills/taobao-shop-create-eticket
python3 ~/.codex/skills/.system/skill-creator/scripts/quick_validate.py skills/taobao-shop-publish-product
```

若当前 Python 缺少 `PyYAML`，请使用包含该依赖的 Python 环境运行校验器。
