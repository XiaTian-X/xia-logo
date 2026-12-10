# 发布：r1

- **基于**: A-v003
- **日期**: 2026-12-10

## 包含的版式
- [x] `primary.svg`（必需：主版）——画圆印：宣纸色底板上，左为黛青圆角方印（208×208，圆角 14），印内一道正在画的圆弧（半径 91、宽 7，自右上起笔渐粗、顺时针约 324° 后圆头收笔，右上留口），“规”镂空居中；右为黛青朱文圆印（半径 104、线宽 12，“夏”实心）；两字同字号同中线，拼音“Guī”“Xià”逐字对齐在下方；526×362，与 A-v003 相同
- [ ] `icon.svg`——不提供（用途只有 GitHub 仓库，暂无方形需求）
- [ ] `horizontal.svg` / `wordmark-cn.svg` / `wordmark-en.svg` / `wordmark-pinyin.svg`——不提供（主版本身即横版，字标暂无使用场景）
- App 图标、网站图标与头像不放在发布里：r1 不设计（只导出 svg）

## 决策依据
- `decisions/001-shortlist-concepts.md`：概念筛选，建成方向 A 琮印、B 线装印、C 田字格印。
- `decisions/002-select-direction-a.md`：选定方向 A、版本 A-v002 画圆，并记录主题色黛青（A-v003）。
- `decisions/003-finalize-a-v003.md`：确认 A-v003 定稿、r1 只含主版与色板整理的取舍。
- 系列评审：`_series/xia/series.md` 2026-12-10“系列评审：通过”（对比 xia r2、guixia A-v003、mengxia r1、muxia r1、tongxia r1、yangxia r1、yinxia r1、yunxia r1）。

## 说明
规夏的首个发布。A-v003 通过系列评审后，用户要求“定稿发布 r1”。主版直接取自 A-v003，颜色均来自色板（daiqing #2F5D62、paper #FBF3E8）。导出目标为 svg；同时生成 latest/ 固定地址副本，并更新仓库 README。

## 评审（追加区）
- 2026-12-10 AI 自审：主版彩色/单色/反白完整，圆弧与起笔渐细在各配色下均可分辨；宣纸底板在 GitHub 浅色与深色模式下表现一致；32px 宽以下起笔渐细不明显、拼音不可读，指南规定最小尺寸。待用户查看发布预览。
