# 发布：r1

- **基于**: H-v003
- **日期**: 2026-12-16

## 包含的版式
- [x] `primary.svg`（必需：主版）——与 H-v003 相同。宣纸色圆角底板 1006×308（圆角 24）：左为霞鹜文楷 Medium 原字“正”（高 228），由上到下靛色渐变（indigo_2→indigo_5）；右为“习以成常”/ DAYFORGE 两行，上下对称、等宽，由左到右靛色渐变（indigo_3→indigo_5）；“夏”朱文圆印在“常”字之后，印底与中文底对齐（半径 33.7，朱橙 vermilion）
- [x] `icon.svg`（纯图形版）——主版中的“正”单独成图：形状、渐变与主版相同，居中放在 360×360 的宣纸色圆角底板上（圆角 24），用于小尺寸与图标类目标
- [ ] `horizontal.svg` / `wordmark-cn.svg` / `wordmark-en.svg` / `wordmark-pinyin.svg`——不提供（主版本身即横版，字标暂无使用场景）
- [ ] `slogan.svg`——不提供。用户要求“只登记文字”，标语排版的 svg 留待系统后续支持
- App 图标、网站图标与头像不放在发布里：App 图标（宣纸底、靛渐变“正”、笔画加粗 13%）在 r1 提交后用 ./logo icon 登记并选定

## 标语
- **中文**：不止为正，习以成常
- **英文**：KeepTrue, DayForge
- **拼音**：Bù zhǐ wéi zhèng, xí yǐ chéng cháng

## 决策依据
- `decisions/001-shortlist-concepts.md`：概念筛选，建成方向 A 四字印、B 羽日、C 锻纹。
- `decisions/002-theme-color-indigo.md`：主题色定为靛（indigo_1–indigo_5），“夏”印用母品牌朱橙。
- `decisions/003-static-wordmark.md`：静态标志改为文字标志（方向 G），“正”作 App 图标、动态标志做“正”的变形；其中“正”的去留后被决策 004 部分取代。
- `decisions/004-font-zheng-lockup.md`：“正”改用文楷原字并加回组合版，建方向 H。
- `decisions/005-finalize-h-v003.md`：以 H-v003 定稿发布 r1，附 icon.svg，登记标语；App 图标与动态标志另行登记。
- 系列评审：`_series/xia/series.md` 中 2026-12-16 的“系列评审：通过”（对比 xia r2、dayforge H-v003、guixia r1、mengxia r1、muxia r1、tongxia r1、yangxia r1、yinxia r1、yunxia r1）。

## 说明
习以成常的首个发布。H-v003 入库后，用户先完成了 App 图标与动态标志“不止为正”的设计，并确认标语、通过系列评审，随后要求正式发稿。主版直接取自 H-v003；icon.svg 取主版中的“正”单独成图。颜色均来自色板：indigo_2 #A1B5D8、indigo_3 #657EB9、indigo_4 #3A4E8C、indigo_5 #1B2755、paper #FBF3E8、vermilion #D9531E。导出目标为 svg、favicon、android。同时生成 latest/ 固定地址副本，并更新仓库首页。

## 评审（追加区）
