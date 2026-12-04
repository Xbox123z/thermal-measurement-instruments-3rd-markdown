# 学习 Skill：三本教科书 + 四套习题解答（拿来就能学、就能做题）

这是一个学习 skill。三本教科书（《热工测量及仪表》第 3 版、《流体力学》第三版上册、下册）已经转成了 AI 能直接读的 Markdown，每张插图都是单独的文件、能单张下载。四套习题（热工 61 题、复习 110 题、流体 25 题、传热 28 题）已经有写好的解答 PDF 和 HTML。你拿到这个仓库，就能直接学、直接做题。不用再转格式，不用再找书。

工作已经全部做完。`FOR-NEXT-AI.md` 和 `HANDOFF.md` 是 2026-12-03 的历史交接文件，留作档案。不用先读它们。直接读这份 README，再读 `SKILL.md`（完整版），就能开始。

## 三本书

| 书 | 仓库里的文件 | 行数 | 大小 | 图 | 页数 | .md 直接下载 | 完整包 .zip 直接下载 |
|---|---|---|---|---|---|---|---|
| 热工测量及仪表 第 3 版（朱小良、方可人，中国电力出版社） | `热工测量及仪表-第3版.md` | 12,166 | 898,279 字节 | 301 | 293 | `https://github.com/Xbox123z/thermal-measurement-instruments-3rd-markdown/releases/download/v1.0/thermal-measurement-instruments-3rd.md` | `https://github.com/Xbox123z/thermal-measurement-instruments-3rd-markdown/releases/download/v1.0/thermal-measurement-instruments-3rd-full.zip`（67,466,831 字节） |
| 流体力学 第三版 上册（丁祖荣） | `fluid-upper/流体力学第三版上册-丁祖荣.md` | 8,143 | 534,462 字节 | 177 | 266 | `https://github.com/Xbox123z/thermal-measurement-instruments-3rd-markdown/releases/download/v1.2/fluid-mechanics-vol1-upper.md` | `https://github.com/Xbox123z/thermal-measurement-instruments-3rd-markdown/releases/download/v1.2/fluid-mechanics-vol1-upper-full-with-pages.zip`（235,210,734 字节） |
| 流体力学 第三版 下册（丁祖荣） | `fluid-lower/流体力学第三版下册-丁祖荣.md` | 11,924 | 623,598 字节 | 230 | 299 | `https://github.com/Xbox123z/thermal-measurement-instruments-3rd-markdown/releases/download/v1.2/fluid-mechanics-vol2-lower.md` | `https://github.com/Xbox123z/thermal-measurement-instruments-3rd-markdown/releases/download/v1.2/fluid-mechanics-vol2-lower-full-with-pages.zip`（253,620,818 字节） |

完整包 `.zip` 里有：`.md` + 全部裁图（`images/`）+ 全部整页原图（`pages/`）。只看文字，下 `.md` 就够。想要图，下完整包，或者按下面“拿图”的办法单张下。

每本书的 `.md` 长这样：每页开头是 `<!-- ===== PDF PAGE N ===== -->`（N 是 PDF 页码），正文按阅读顺序排，公式是 LaTeX，插图嵌在原位，每页末尾附一张整页原图。

## 找题：拿到原题里的所有信息（五样缺一不可）

做题之前，先把原题的五样东西找齐。少一样，就别动手做题。

1. 原题文字（题干原样）。
2. 数学公式（带编号的公式，如 `(2-18)`、`(B2.1.5)`、`(C4.5.1)`）。
3. 数字（题里的全部数值，如 `164.27Ω`、`241.6 Pa`）。
4. 配图（题里提到的每一张图，每张都能单张下载，办法见下面“拿图”）。
5. 页末整页原图（那一页末尾的 `![整页图](pages/pNNN.png)`，用来对照原书）。

### 主人随口说“3-5”“7-2”，是什么意思

那是作业题号：第 3 章第 5 题、第 7 章第 2 题。去 `homework/relay-package-grounded.md`（热工 61 题的定位包）里搜，题干和书里出处都在。

例子：“3-5” → 在 `homework/relay-package-grounded.md` 里搜 `3-5` → 原题是“某测热电阻阻值的显示仪表……求仪表示值为 164.27Ω 时的测温误差” → 出处是附录表 I-11（150°C 行含 164.27Ω）→ 答案在 `homework/习题61题_完整解答.pdf` 里。

注意：“3-5”在热工书里也可能是公式 (3-5)、图 3-5、表 3-5。如果定位包里没有，就按这个查：搜 `tag{3-5}` 找公式，搜 `图3-5` 找图，搜 `表3-5` 找表。

### 书里的例题怎么找（例题是重点）

热工书里带编号的例题只有 7 道，全在第 2 章：`【例2-1】` 到 `【例2-7】`。搜的时候把【】一起抄上。

例子：“【例2-6】” → 在热工 `.md` 里搜 `【例2-6】` → 在 PDF 第 27 页（书 p.20），原题全文、公式、数都在那一页。

流体的例题是 `[例 B2.4.1]`、`[例 C4.5.1]` 这种。搜的时候抄 `例 B2.4.1`（带空格）。

例子：“B2.4.1” → 在上册 `.md` 里搜 `例 B2.4.1` → 在 PDF 第 79 页（书 p.58），原题是“由速度场求加速度”，速度场公式、要求、整页原图全在那一页。

例子：“C4.5.1” → 在下册 `.md` 里搜 `例 C4.5.1` → 在 PDF 第 176 页（书 p.155），原题是“平板层流边界层近似计算”。

### 课后习题怎么找（BP / CP）

流体上册的习题题号是 `BPx.x.x`（如 `BP3.8.1`），下册是 `CPx.x.x`（如 `CP3.8.1`）。直接搜题号。

例子：“BP3.8.1” → 在上册 `.md` 里搜 `BP3.8.1` → 在 PDF 第 157 页（书 p.136），原题是“试说明涡量输运方程中各项的物理意义”。

例子：“CP3.8.1” → 在下册 `.md` 里搜 `CP3.8.1` → 题目在 PDF 第 161 页（书 p.140），答案在 PDF 第 283 页（书 p.262），答案是 `Δp=241.6 Pa`。

### 公式、表格怎么找

- 公式：搜 `\tag` 后面的编号。热工搜 `tag{2-18}`（公式 2-18）；上册搜 `tag{B2.1.5}`（公式 B2.1.5）；下册搜 `tag{C4.5.1}`（公式 C4.5.1）。
- 表格：直接搜表号，如 `表 10-4`。
- 页码换算：热工，书页 = PDF 页 − 7；流体上、下册，书页 = PDF 页 − 21。引用时写书页号。
- 定位到页：每页开头都有 `<!-- ===== PDF PAGE N ===== -->`。搜 `PDF PAGE 79` 就能跳到 PDF 第 79 页。

### 先查定位包（题→书页的对照表）

做题之前，先查定位包。它告诉你每道题在书的哪一章、哪一页、哪个公式。

- 热工 61 题：`homework/relay-package-grounded.md`（58/61 已定位；3-3 Rθ 是“书中无此内容”）。
- 复习 110 题：`review/relay-package-grounded.md`（109/110 已定位；三-25 有一个小项待核实）。

## 拿图：单张下载，不用下整包

每张插图在 `.md` 里都是 `<img src="images/文件名">`，图题在图旁边。每张图都是仓库里单独一个文件，都能单张下载。

办法：把 `images/` 换成 raw 地址，再加文件名。

- 热工的图在仓库根目录 `images/`：下载地址是 `https://raw.githubusercontent.com/Xbox123z/thermal-measurement-instruments-3rd-markdown/main/images/` + 文件名。
- 上册的图在 `fluid-upper/images/`：下载地址是 `https://raw.githubusercontent.com/Xbox123z/thermal-measurement-instruments-3rd-markdown/main/fluid-upper/images/` + 文件名。
- 下册的图在 `fluid-lower/images/`：下载地址是 `https://raw.githubusercontent.com/Xbox123z/thermal-measurement-instruments-3rd-markdown/main/fluid-lower/images/` + 文件名。

真实例子：下册 `.md` 里有一行 `<img src="images/p026_img_in_image_box_113_1120_516_1331.jpg" ...>`（PDF 第 26 页的图）。单张下载地址就是：

`https://raw.githubusercontent.com/Xbox123z/thermal-measurement-instruments-3rd-markdown/main/fluid-lower/images/p026_img_in_image_box_113_1120_516_1331.jpg`

另外两个真实例子：

- 上册 PDF 第 2 页的图：`https://raw.githubusercontent.com/Xbox123z/thermal-measurement-instruments-3rd-markdown/main/fluid-upper/images/fig_p002_1.png`
- 热工 PDF 第 4 页的图：`https://raw.githubusercontent.com/Xbox123z/thermal-measurement-instruments-3rd-markdown/main/images/p004_img_1.png`

整页图同理：每页末尾的 `![整页图](pages/pNNN.png)`，把 `pages/` 换成 raw 地址就能单张下。

- 上册整页图例子：`https://raw.githubusercontent.com/Xbox123z/thermal-measurement-instruments-3rd-markdown/main/fluid-upper/pages/p001.png`
- 热工整页图例子：`https://raw.githubusercontent.com/Xbox123z/thermal-measurement-instruments-3rd-markdown/main/pages/p001.png`

不想一张一张下，就下完整包 `.zip`（见上面“三本书”的表）。

## 拿习题解答：四套 PDF + HTML

| 习题 | PDF 直接下载 | HTML 直接下载 |
|---|---|---|
| 热工测量习题 61 题 | `https://github.com/Xbox123z/thermal-measurement-instruments-3rd-markdown/releases/download/v1.2.1/thermal-61-solutions.pdf`（5,763,688 字节） | `https://github.com/Xbox123z/thermal-measurement-instruments-3rd-markdown/releases/download/v1.2.1/thermal-61-solutions.html` |
| 热工测量复习题 110 题 | `https://github.com/Xbox123z/thermal-measurement-instruments-3rd-markdown/releases/download/v1.2.1/thermal-110-solutions.pdf`（9,207,486 字节） | `https://github.com/Xbox123z/thermal-measurement-instruments-3rd-markdown/releases/download/v1.2.1/thermal-110-solutions.html` |
| 流体力学作业 25 题 | `https://github.com/Xbox123z/thermal-measurement-instruments-3rd-markdown/releases/download/v1.2.1/fluid-25-solutions.pdf`（2,859,105 字节） | `https://github.com/Xbox123z/thermal-measurement-instruments-3rd-markdown/releases/download/v1.2.1/fluid-25-solutions.html` |
| 传热学作业 28 题（第 2–6 章） | `https://github.com/Xbox123z/thermal-measurement-instruments-3rd-markdown/releases/download/v1.2.1/heat-transfer-28-solutions.pdf`（5,114,356 字节） | `https://github.com/Xbox123z/thermal-measurement-instruments-3rd-markdown/releases/download/v1.2.1/heat-transfer-28-solutions.html` |

流体 25 题的题号清单在 `fluid-homework-25.md` 里。传热 28 题出自杨世铭《传热学》第 6 版第 2–6 章。

原版教科书 PDF：

- 流体上、下册原版 PDF 在 Release v1.1：上册 `https://github.com/Xbox123z/thermal-measurement-instruments-3rd-markdown/releases/download/v1.1/fluid-mechanics-vol1-upper.pdf`（54,787,514 字节），下册 `https://github.com/Xbox123z/thermal-measurement-instruments-3rd-markdown/releases/download/v1.1/fluid-mechanics-vol2-lower.pdf`（102,645,322 字节）。
- 热工原版 PDF 在谷歌云盘：`https://drive.google.com/file/d/1EqSr5l-rOhtq5iSGHEkX6Y38jnygYQU3/view`（293 页，17,481,712 字节）。

## 做题格式（主人定的，照做）

1. 先读教科书再做题。每个答案都要有书中出处（章节、页码、公式号）。书里没有，就写“书中无此内容”，不编造。
2. 答案读起来像一道解出来的题：少量代入公式 + 几句结论。不复述原理。
3. 公式要预渲染进文件本身（服务端 MathJax tex-svg，离线能看）。不在聊天里贴 LaTeX 源码。不用 CDN。不用黑代码框。
4. 用模板 `homework/homework_template.html`、`review/review_template.html`。填副本，不动原件。

## 怎么做出来的（很短）

扫描 PDF → tesseract OCR 出骨架（每页标记 + 页末整页图）→ 直接读整页原图逐块校对（原图是唯一依据，印误保留原样记进 QA）→ 裁图流水线把图裁出来、逐图定夺、嵌回原位 → 核验（标记齐全、断链 0、正文 0 行被改）→ Release + 云盘同步。完整版见 `SKILL.md`。这套活是 Glimmer 自己做的，不用 Gemini、不用 agy、不用浏览器任务。

`QA-uncertain.md` 是每本书的存疑清单（印误、待核对），不是答案。做题时只看它一眼就行，不用细读。
