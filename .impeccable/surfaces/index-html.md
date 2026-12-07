---
version: 1
slug: "index-html"
primary_target: "index.html"
related_targets: []
---

## Scope and visitor mode

首页（着陆页）整页重设计，世界延续到博客主题。Persuade：访客看完应知道"这是谁、会什么、去哪继续看"，并能直达作品、联系方式与博客。

## Chosen direction

冒险家手册（提瓦特/星舰野外指南）：整页是一本摊开的手册，每屏一章；左页写人，右页画路线；虚线路线串联 出发→技能营地→作品高地→通信站。保留：背景图与遮罩、导航栏、全屏分页（scroll-snap）、全部文案与事实。

## Direction contract

THESIS: 首页是一本摊开的冒险家手册，滚动即翻章；拒绝"居中大标题+按钮行+卡片网格"的模板首屏。
OWN-WORLD: 浅青纸面（#f4f8f2/#e9f0ea）、松墨文字（#24402f/#40604e）、虚线路线与图针（#7ba694/#b0642f）、页缝装订线与章节标；书法名 + 无衬线正文 + 等宽地图注记；组件=书页、章节标、虚线路径、图针、印章。亮色，与星空背景通过半透明白遮罩衔接。
STORY: 翻开手册先认识"谁在出发"，沿右侧路线依次经过技能营地、作品高地、通信站，每章都可直达博客。
FIRST VIEWPORT: 1440×900 居中双页摊开：左页书法名+标语+八枚行李牌+三按钮+四社交孔；右页手绘路线图（起点→营地→高地→通信站）与图例；底部书签条"沿路线前进"。
FORM: 第 7 / 7（手工手册系），seed: 21f372e6f573c658。
FINISH: unreviewed and undocumented is unfinished; this build ends with the finish review, the verdict, DESIGN.md, and every shipping raster carrying its provenance.

## Constraints

文案与事实逐字保留；背景、导航、scroll-snap 与博客分页不变；图标只用线稿 SVG；WCAG AA；390px 竖屏成立；prefers-reduced-motion 友好。

## Open decisions

博客主题沿用同一世界（书页化列表/文章/评论）；DESIGN.md 于验收后写入。
