# 学习 Skill：三本教科书 + 四套习题解答（拿来就能学、就能做题）

这是一个学习 skill。三本教科书（《热工测量及仪表》第 3 版、《流体力学》第三版上册、下册）已经转成了 AI 能直接读的 Markdown，每张插图都是单独的文件、能单张下载。四套习题（热工 61 题、复习 110 题、流体 25 题、传热 28 题）已经有写好的解答 PDF 和 HTML。你拿到这个仓库，就能直接学、直接做题。不用再转格式，不用再找书。

工作已经全部做完。`FOR-NEXT-AI.md` 和 `HANDOFF.md` 是 2026-12-03 的历史交接文件，留作档案。不用先读它们。直接读这份文件，就能开始。

仓库：`https://github.com/Xbox123z/thermal-measurement-instruments-3rd-markdown`（公开）。
云盘：谷歌云盘文件夹「热工测量」，`https://drive.google.com/drive/folders/149z-vp5MknU1XEoQuj9wTZgTzLCF5h0A`。

## 1. 三本书

| 书 | 仓库里的文件 | 行数 | 大小 | 图 | 页数 | .md 直接下载 | 完整包 .zip 直接下载 |
|---|---|---|---|---|---|---|---|
| 热工测量及仪表 第 3 版（朱小良、方可人，中国电力出版社） | `热工测量及仪表-第3版.md` | 12,166 | 898,279 字节 | 301 | 293 | `https://github.com/Xbox123z/thermal-measurement-instruments-3rd-markdown/releases/download/v1.0/thermal-measurement-instruments-3rd.md` | `https://github.com/Xbox123z/thermal-measurement-instruments-3rd-markdown/releases/download/v1.0/thermal-measurement-instruments-3rd-full.zip`（67,466,831 字节） |
| 流体力学 第三版 上册（丁祖荣） | `fluid-upper/流体力学第三版上册-丁祖荣.md` | 8,143 | 534,462 字节 | 177 | 266 | `https://github.com/Xbox123z/thermal-measurement-instruments-3rd-markdown/releases/download/v1.2/fluid-mechanics-vol1-upper.md` | `https://github.com/Xbox123z/thermal-measurement-instruments-3rd-markdown/releases/download/v1.2/fluid-mechanics-vol1-upper-full-with-pages.zip`（235,210,734 字节） |
| 流体力学 第三版 下册（丁祖荣） | `fluid-lower/流体力学第三版下册-丁祖荣.md` | 11,924 | 623,598 字节 | 230 | 299 | `https://github.com/Xbox123z/thermal-measurement-instruments-3rd-markdown/releases/download/v1.2/fluid-mechanics-vol2-lower.md` | `https://github.com/Xbox123z/thermal-measurement-instruments-3rd-markdown/releases/download/v1.2/fluid-mechanics-vol2-lower-full-with-pages.zip`（253,620,818 字节） |

完整包 `.zip` 里有：`.md` + 全部裁图（`images/`）+ 全部整页原图（`pages/`）。只看文字，下 `.md` 就够。想要图，下完整包，或者按下面“拿图”的办法单张下。

每本书的 `.md` 长这样：每页开头是 `<!-- ===== PDF PAGE N ===== -->`（N 是 PDF 页码），正文按阅读顺序排，公式是 LaTeX，插图嵌在原位，每页末尾附一张整页原图。

## 2. 找题：拿到原题里的所有信息（五样缺一不可）

做题之前，先把原题的五样东西找齐。少一样，就别动手做题。做完题之后，也按这五样对一遍：答案里的公式、数字、图，是不是都跟原题对得上。

1. 原题文字（题干原样）。
2. 数学公式（带编号的公式，如 `(2-18)`、`(B2.1.5)`、`(C4.5.1)`）。
3. 数字（题里的全部数值，如 `164.27Ω`、`241.6 Pa`）。
4. 配图（题里提到的每一张图，每张都能单张下载，办法见下面“拿图”）。
5. 页末整页原图（那一页末尾的 `![整页图](pages/pNNN.png)`，用来对照原书）。

### 2.1 主人随口说“3-5”“7-2”，是什么意思

那是作业题号：第 3 章第 5 题、第 7 章第 2 题。去 `homework/relay-package-grounded.md`（热工 61 题的定位包）里搜，题干和书里出处都在。

例子：“3-5” → 在 `homework/relay-package-grounded.md` 里搜 `3-5` → 原题是“某测热电阻阻值的显示仪表……求仪表示值为 164.27Ω 时的测温误差” → 出处是附录表 I-11（150°C 行含 164.27Ω）→ 答案在 `homework/习题61题_完整解答.pdf` 里。

例子：“7-2” → 在 `homework/relay-package-grounded.md` 里搜 `7-2` → 原题是“为什么弹簧管压力表测量的是电压？……把它移到真空中，指示值会不会改变？”。

注意：“3-5”在热工书里也可能是公式 (3-5)、图 3-5、表 3-5。如果定位包里没有，就按这个查：搜 `tag{3-5}` 找公式，搜 `图3-5` 找图，搜 `表3-5` 找表。

### 2.2 书里的例题怎么找（例题是重点）

热工书里带编号的例题只有 7 道，全在第 2 章：`【例2-1】` 到 `【例2-7】`。搜的时候把【】一起抄上。其他章节没有带编号的例题，只有行文里的“例如：”。

例子：“【例2-6】” → 在热工 `.md` 里搜 `【例2-6】` → 在 PDF 第 27 页（书 p.20），原题全文、公式、数都在那一页。

流体的例题是 `[例 B2.4.1]`、`[例 C4.5.1]` 这种。搜的时候抄 `例 B2.4.1`（带空格）。

例子：“B2.4.1” → 在上册 `.md` 里搜 `例 B2.4.1` → 在 PDF 第 79 页（书 p.58），原题是“由速度场求加速度”，速度场公式、要求、整页原图全在那一页。

例子：“C4.5.1” → 在下册 `.md` 里搜 `例 C4.5.1` → 在 PDF 第 176 页（书 p.155），原题是“平板层流边界层近似计算”。

### 2.3 课后习题怎么找（BP / CP）

流体上册的习题题号是 `BPx.x.x`（如 `BP3.8.1`），下册是 `CPx.x.x`（如 `CP3.8.1`）。直接搜题号。流体的例题是 `BEx.x.x` / `CEx.x.x`（如 `BE3.6.1`），跟习题分开。

例子：“BP3.8.1” → 在上册 `.md` 里搜 `BP3.8.1` → 在 PDF 第 157 页（书 p.136），原题是“试说明涡量输运方程中各项的物理意义”。

例子：“CP3.8.1” → 在下册 `.md` 里搜 `CP3.8.1` → 题目在 PDF 第 161 页（书 p.140），答案在 PDF 第 283 页（书 p.262），答案是 `Δp=241.6 Pa`。题目和答案都在同一本 `.md` 里，搜同一个题号就能都找到。

### 2.4 公式、表格、章节怎么找

- 公式：搜 `\tag` 后面的编号。热工搜 `tag{2-18}`（公式 2-18）；上册搜 `tag{B2.1.5}`（公式 B2.1.5）；下册搜 `tag{C4.5.1}`（公式 C4.5.1）。注意：搜的时候抄 `tag{...}`，不要只搜 `(2-18)` 这种括号形式，括号形式在正文里是引用，不一定找得到公式本身。
- 表格：直接搜表号，如 `表 10-4`。
- 章节：搜节标题，如 `B3.1.1` 是上册的节标题“流体运动的连续性原理”，搜 `B3.1.1` 就能跳到那一节。
- 页码换算：热工，书页 = PDF 页 − 7；流体上、下册，书页 = PDF 页 − 21。引用时写书页号。
- 定位到页：每页开头都有 `<!-- ===== PDF PAGE N ===== -->`。搜 `PDF PAGE 79` 就能跳到 PDF 第 79 页。

### 2.5 先查定位包（题→书页的对照表）

做题之前，先查定位包。它告诉你每道题在书的哪一章、哪一页、哪个公式。

- 热工 61 题：`homework/relay-package-grounded.md`（58/61 已定位；3-3 Rθ 是“书中无此内容”；6-4、8-7 两题要多核对一下）。
- 复习 110 题：`review/relay-package-grounded.md`（109/110 已定位；三-25 有一个小项待核实，其余都已定位）。

## 3. 拿图：单张下载，不用下整包

每张插图在 `.md` 里都是 `<img src="images/文件名">`，图题在图旁边。每张图都是仓库里单独一个文件，都能单张下载。不用为了看一张图去下几百 MB 的整包。

办法：把 `images/` 换成 raw 地址，再加文件名。也就是：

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
- 下册整页图例子：`https://raw.githubusercontent.com/Xbox123z/thermal-measurement-instruments-3rd-markdown/main/fluid-lower/pages/p001.png`
- 热工整页图例子：`https://raw.githubusercontent.com/Xbox123z/thermal-measurement-instruments-3rd-markdown/main/pages/p001.png`

不想一张一张下，就下完整包 `.zip`（见上面“三本书”的表）。

## 4. 拿习题解答：四套 PDF + HTML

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

## 5. 做题格式（主人定的，照做）

1. 先读教科书再做题。每个答案都要有书中出处（章节、页码、公式号）。书里没有，就写“书中无此内容”，不编造。
2. 答案读起来像一道解出来的题：少量代入公式 + 几句结论。不复述原理。
3. 公式要预渲染进文件本身（服务端 MathJax tex-svg，离线能看）。不在聊天里贴 LaTeX 源码。不用 CDN。不用黑代码框。
4. 用模板 `homework/homework_template.html`、`review/review_template.html`。填副本，不动原件。
5. 做题流程：先做定位（每题写清出处，见 §2.5）→ 按模板填答案 → 公式预渲染（`node prerender_agy.js <in.html> <out.html>`）→ 转 PDF（`./print_pdf.sh <in.html> <out.pdf>`）→ 核验（题数逐题数：61/61、110/110、25/25、28/28；占位符 0 个；公式无残余 `$...$`；无黑代码框）。

## 6. 怎么做出来的（这套书是怎么转成的）

这套书是照着邱关源《电路》第 6 版那个仓库（`https://github.com/Xbox123z/circuit-qiu-6th-markdown`）做的：单文件 `.md` + 插图从原页裁切嵌回原位 + 每页末尾附整页原图。

步骤很短，一共五步：

1. 扫描 PDF → tesseract OCR 出骨架。每页一个 `<!-- ===== PDF PAGE N ===== -->` 标记，公式写成 LaTeX，表格还原成 Markdown 表格，每页末尾留整页原图链接。
2. 直接读整页原图，逐块校对。全书按约 20 页一块，每块重读原图、重建正文和公式。原图是唯一依据：任何旧结论跟原图冲突，都以原图为准。原书印错了，照原样保留，只记进 QA，不悄悄改对。校对时要特别验三样东西：金属名（铂、铜、镍、铟很容易被 OCR 认错）、希腊字母和上下标、算术（书里本身也有算错的地方）。
3. 裁图流水线把图裁出来。程序自动从原页上把插图裁出来，存进 `images/`；然后逐张看原图定夺：碎片、公式行、二维码、装饰字、重复图删掉；漏掉的图手工补裁；合图（一文件覆两图）在两个图题处各引一次。
4. 把图嵌回原位。电路版格式：`<div style="text-align: center;"><img src="images/xxx.jpg" alt="Image" width="NN%" /></div>`，图题留在图旁边。
5. 核验，再发布。核验四件事：页标记齐全、全部 `<img>` 的图都存在（断链 0）、正文 0 行被改、抽查十几张图都对。然后推上 GitHub（Release：原版 PDF + 完整包 `.zip`，干净 ASCII 名，直接下载链接），再同步到谷歌云盘。

这套活是 Glimmer 自己做的，不用 Gemini、不用 agy、不用浏览器任务。

`QA-uncertain.md` 是每本书的存疑清单（印误、待核对），不是答案。做题时只看它一眼就行，不用细读。

## 7. 下次做类似工作，照这份做

下次主人让另一个 AI 做类似的活（转另一本教科书），那个 AI 照着下面这份清单就能立刻重复现在这套工作流。每一步都写了输入、输出、验收标准。照抄就行。

### 第 1 步：拿扫描 PDF，用 tesseract OCR 出骨架

- 输入：扫描版 PDF（有文字层也行，没有也行）。先确认总页数。
- 做法：按页渲染成灰度图（200 DPI）。tesseract 5.3.4，`chi_sim+eng`，`--psm 6`，每页出 TSV。再组装成单个 `.md`：每页开头标 `<!-- ===== PDF PAGE N ===== -->`（N 是 PDF 页码）；公式写成 LaTeX；表格还原成 Markdown 表格；每页末尾留整页原图链接 `![整页图](pages/pNNN.png)`。
- 输出：单个 `.md` 骨架 + `pages/`（全部整页原图）。
- 验收：页标记数 = PDF 总页数，标记按顺序排，没有缺页；`$` 总数是偶数；没有“……”占位。

### 第 2 步：直接读整页原图，逐块校对

- 输入：第 1 步的骨架 + `pages/` 整页原图 + 每本书的 `QA-uncertain.md`（一开始是空的，边校对边记）。
- 做法：全书按约 20 页一块。每块只写草稿，不改骨架、不改 QA、不推 GitHub。直接看原图（放大看小字、看清希腊字母和上下标），逐页重建正文、公式、表格。每块草稿末尾附两样东西：“QA 裁定”（逐条写：保留、修正还是删除，依据是哪张原图）和“印误保留清单”（原书印错照原样保留，记进 QA）。
- 必验三样东西：金属名（铂、铜、镍、铟最容易被 OCR 认错，每个都要按原图放大核对）；希腊字母和上下标（μ、σ、δ、θ、Δ最容易错，公式一律按原图重建）；算术（每道例题的数都要验算一遍，书里本身也有算错的地方，验出来是书错就保留原样记 QA，不要悄悄改对）。
- 输出：每块一份校对草稿 + 更新后的 QA 清单。
- 验收：草稿里的每一处改动都有原图依据；原书印错的地方都保留原样并记进了 QA；没有编造补全。

### 第 3 步：裁图流水线把图裁出来，逐图定夺，嵌回原位

- 输入：第 2 步校对好的骨架 + `pages/` 整页原图。
- 做法：先跑裁图流水线（Python + PIL + numpy + scipy 连通域检测，纯本地；先跑 20 页试点，确认 0 误检再全书跑）。流水线跑完，逐张看原图定夺：碎片、公式行、二维码、章节装饰字、黑条、重复图删掉；多框并集的图重裁；流水线漏掉的图手工补裁；旧裁图逐张核对，不完整的退役。合图（一文件覆两图）在两个图题处各引一次。最后按电路版格式嵌回：`<div style="text-align: center;"><img src="images/xxx.jpg" alt="Image" width="NN%" /></div>`，width 按图在原页的相对宽度给；图题留在图旁边，不塞进裁图里。
- 输出：`images/`（全部裁图）+ 嵌好图的 `.md` + `images/manifest.json` + `manifest.md`（图号→文件映射）。
- 验收：每张图都是 `images/` 下的独立文件；图题和裁图一一对应；行政标记（无裁图、待补裁、须重裁）全部清零。

### 第 4 步：核验

- 输入：第 3 步嵌好图的 `.md`。
- 做法：四件事：页标记齐全；全部 `<img>` 的 src 都存在（断链 0）；拿嵌图前的骨架逐行比对，正文 0 行被改、被删（只新增图行）；抽查十几张图，图题和裁图一一对应。
- 输出：核验报告（`EMBED-VERIFY.md` / `CROP-REPORT.md`）。
- 验收：四件事全过，才能往下走。有一件不过，就回第 3 步重做。

### 第 5 步：推库 + Release + 云盘同步

- 输入：第 4 步核验通过的 `.md` + `images/` + `pages/`。
- 做法：打完整包 `.zip`（`.md` 在根目录，`images/`、`pages/` 为子目录；干净 ASCII 名）。推上 GitHub（先 `git fetch`，fast-forward，不用 force；冲突时不要覆盖，停下汇报）。开 Release：原版 PDF + 完整包 `.zip` 各一个资产；习题解答另开合集 Release。上传前先把文件复制成 ASCII 名再传，绝对不要用 `gh release upload ...#新名` 语法（它会误建一个名为 `-.md` 的多余资产）。上传后逐个下载验证（大小 + sha256 跟本地一致）。再同步到谷歌云盘文件夹。
- 输出：GitHub 提交 + Release 资产 + 云盘文件。直接下载链接格式：`https://github.com/<用户名>/<仓库>/releases/download/<tag>/<资产名>`。
- 验收：每个资产都能直接下载，大小和 sha256 跟本地一致；超 100 MB 的文件绝对不要 commit 进 git，只放 Release 资产。

### 第 6 步：做题

- 输入：教科书 `.md` + 定位包（题→书页的对照表）。
- 做法：先做定位：每道题写清出处（章节、页码、公式号），写成定位包；书里没有的标“书中无此内容”，不编造。按模板填答案（填副本，不动原件）。公式预渲染进文件本身（服务端 MathJax tex-svg，离线能看）。转 PDF。核验：题数逐题数（61/61、110/110、25/25、28/28），占位符 0 个，公式无残余 `$...$`，无黑代码框。
- 输出：HTML + PDF 各一份，同步云盘。
- 验收：每个答案都有书中出处；答案读起来像一道解出来的题（少量代入公式 + 几句结论，不复述原理）；公式离线能看；题数对得上。

## 8. 当前状态（2026-12-04 定稿快照）

| 书 | 骨架 | 行数 / 字节 | 图 | 标记 | QA | 提交 | Release |
|---|---|---|---|---|---|---|---|
| 流体上册 | `fluid-upper/流体力学第三版上册-丁祖荣.md` | 8,143 / 534,462 | 177 | 266 | 0 条未解决 | 0ef8395 | v1.2 |
| 流体下册 | `fluid-lower/流体力学第三版下册-丁祖荣.md` | 11,924 / 623,598 | 230 | 299 | 84 条（全为印误/核对记录） | 0ef8395 | v1.2 |
| 热工测量 | `热工测量及仪表-第3版.md`（仓库根目录） | 12,166 / 898,279 | 301 | 293 | 553 条全解 + 6 条增补核验，未解决 0 条 | 0ef8395 | v1.0 |

- 上册两处旧结论已被原图推翻：p80 例 B2.4.1，书印的是 `$tyt$`（即 `$t^2y$`），书是对的；p158 BP3.8.2，积分号里是 `$p$`（压强），书是对的。不要信转述，只信原图。
- 下册第 9 块（PDF 161–180）已重核：134 条 QA 删得全对，0 条恢复；p123“管长为”不缺；(C4.5.17) 系数是 0.037。
- 热工已知不完美：4 张半裁（p039 图 1-5、p044、p063、p064 各一张，图题文字描述已补全），记在 `textbook/CROP-REPORT.md`。

注意：本节数字是定稿时的快照，会变。用的时候以磁盘实测（`wc -l`、`grep -c "PDF PAGE"`）为准，不要照抄本节数字。
