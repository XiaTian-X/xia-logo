# 发布：r2

- **基于**: r1
- **日期**: 2026-12-17

## 包含的版式
- [x] `primary.svg`（必需：主版）
- [x] `icon.svg`（可选：纯图形版，用于小尺寸与图标类目标；缺省时用 primary）
- [ ] `horizontal.svg` / `wordmark-cn.svg` / `wordmark-en.svg` / `wordmark-pinyin.svg`（可选：带文字的组合版）
- [ ] `slogan.svg`（可选：标志与标语的组合版，标语须在下方“标语”一节登记）
- [ ] `tagline.svg`（可选：只有标语、不含标志的排版，用登记的字体转曲，标语须在下方“标语”一节登记）
- App 图标、网站图标与头像不放在发布里：用 ./logo icon 单独设计（没有时导出按标志自动排版）

## 标语
<!-- 两句之间用 2 个半角空格、不加标点，中、拼、英一致，如“不止为正  习以成常”“Bù zhǐ wéi zhèng  xí yǐ chéng cháng”“KeepTrue  DayForge” -->
- **中文**：不止为正  习以成常
- **拼音**：Bù zhǐ wéi zhèng  xí yǐ chéng cháng
- **英文**：KeepTrue  DayForge

## 决策依据
- `decisions/001-shortlist-concepts.md` 至 `decisions/005-finalize-h-v003.md`：标志的设计与定稿依据，同 r1（H-v003）。
- `decisions/008-slogan-spacing-r2.md`：出 r2 改登记标语，按中 / 拼 / 英排列，两句之间用 2 个半角空格；应用图标与动态标志不跟进。
- `decisions/009-select-tagline-ruby.md`：选定注音标语图 001-ruby/v001（独立标语图，不随发布）。
- 系列评审：沿用 `_series/xia/series.md` 中 2026-12-16 的“系列评审：通过”（H-v003）；r2 未改动标志。

## 说明
只为改登记的标语：r1 用逗号分句、按中 / 英 / 拼排列，用户要求改为中 / 拼 / 英、两句之间 2 个半角空格（印夏标语规范，YinXia 05b62cc）。`primary.svg`、`icon.svg` 由 r1 原样复制，逐字节相同；颜色、导出目标与 r1 相同。同时以独立标语图 001-ruby 提供标语排版，首页展示卡改为 readme 封面（宣传资料）。

## 评审（追加区）
（对生成的版式的评审意见）
