# 学习 Skill：教科书转 Markdown + 习题解答规范

> 本文件是给任何一个新开对话的 AI 看的：拿到本仓库地址，就按下面两套方法干活。已做成的例子：①电路邱关源第 6 版（仓库 `Xbox123z/circuit-qiu-6th-markdown`）；②传热学 28 题（本仓库 `heat-transfer/`）；③热工测量第 3 版（本仓库，教科书 Markdown + 61/110 两份习题终版）；④流体力学第三版上、下册（本仓库 `fluid-upper/`、`fluid-lower/`，Release v1.2）；⑤流体力学作业 25 题（本仓库 `fluid/`）。

## A. 教科书 PDF → Markdown 工作流

### 主路：脚本 OCR（不要用模型逐页念，慢且会截断）

1. **准备**：扫描版 PDF（无文字层也行）。先确认总页数（`pdfinfo`），按页渲染成灰度图（200 DPI，`pdftoppm`）。
2. **OCR**：tesseract 5.3.4，`chi_sim+eng`，`--psm 6`，每页出一个 TSV（`tesseract pNNN.png pNNN --psm 6 tsv`）。中文为主的书就用 `chi_sim`；公式多的页可另试 `--psm 3` 对照。
3. **组装**：按页拼成单个 `.md`，逐页组织，每页开头标 `PDF PAGE` 标记；公式写成 LaTeX（行间 `$$...$$`，行内 `$...$`）；表格还原成 Markdown 表格（还不回来的进 QA 清单，别硬编）；插图从原页裁切，`images/pNNN_fig_K.png`，正文里引用。
4. **QA**：逐项记 `QA-uncertain.md`（公式不确定、表格未还原、OCR 乱码行），覆盖到页；再做 10 页抽查，对照原图逐字核对。`TEXTBOOK-INDEX.md` 写章节索引 + 全书表格清单 + 附录核实。
5. **页码换算**：先算清 PDF 页与书页的偏移（热工测量第 3 版：PDF 页 = 书页 + 7，全文通用），全文统一用书页号引用，QA 里写清换算。
6. **打包**：单个 `.md` + `images/` + `pages/`（整页原图）+ `TEXTBOOK-INDEX.md` + `QA-uncertain.md` + `README.md` + `NOTES.md`，打一个 `.zip`。单个文件超 50 MB 时 GitHub 会警告但接受；**超 100 MB 的文件绝对不要 commit 进 git**（会被拒），改放 Release 资产。
7. **发布**：新建公开 GitHub 仓库，push 到 main，发 Release v1.0（资产：`.md` + `.zip`）；同步一份到 Google Drive 对应文件夹。

### 辅路：Gemini 网页版作校对（只作校对，不当主路）

- 模型 Neon，中档思考强度；每次只发 **20 页**（30 页一段会生成后回滚消失；整本一次发不下，会超时 / 拒答）。
- 每段完成后用“复制”取走 Markdown 全文，存成转录稿。
- **质量警告**：Gemini 会把正文截断成“……”，只算转录稿，不能当逐字复本；公式、表格、例题基本完整。最终稿以脚本 OCR 版为准，Gemini 稿只用来校对 OCR 疑点。
- 刷新 / 换标签后模型档位显示会回到仅显示“Neon”，每次发送前在模型菜单里复核“中”是否仍被选中。

### 坑（都是今天实测踩过的）

- 单次会话 / 单次汇报装不下整本逐字稿（565 页直接失败；49 分钟只做了 59 页）。
- git 单文件 100 MB 上限；Release 资产上限 2 GB（流体下册 102.6 MB 只能放 Release 资产）。
- 附录分度表要以扫描原图核实，不要信提取器的“附录没有表”——热工附录确有分度表 I-2～I-12。
- 提取步骤可能被安全分类器拦掉：被拦的步骤不重派，改从 Markdown / 脚本 OCR 里取内容。

## B. 习题答题规范

### 做题前：先读完教科书，再做题

- 每个答案都要能在书里找到出处（定义、公式、数值、分度表、附录表）。先做 grounding：逐题定位出处，写成 relay 包（每题：题干 + 出处章节 / 页码 / 公式号 + 疑点）。
- 疑难先翻书核实，不许猜。书中没有的内容标明“书中无此内容”，不许编。
- 印误要裁决：题干与书矛盾时以书为准，并在答案里注明（如“电压”是“表压”印误）。

### 答案格式

- 像一道解好的题：少量代入公式 + 几句结论，不复述原理，不写大段论述。
- 题目原文和教材插图忠实还原；需要作图的地方认真画图。
- **公式必须预渲染进文件本身**：服务端 MathJax tex-svg，离线可显示、无脚本加载。不要输出纯文本公式（如 `u_C(0+)`、`e^(-t/τ)`），不要用 CDN 加载 MathJax，不要留 LaTeX 乱码。交付前渲染页面并查看验证。
- **无黑色代码框**：答案里不出现 `<pre>` / `<code>` 块。
- 成品：HTML + PDF 各一份，同步 Google Drive。

### 做题流程

1. Grounding：relay 包（见 `homework/relay-package-grounded.md`、`review/relay-package-grounded.md` 的格式：每题出处 + 待核实项 + “书中无此内容”项）。
2. 模板：先建带占位的答案 HTML（`homework_template.html` / `review_template.html`，占位符 `AGY-ANSWER`），做题时只填副本，绝不动原模板。
3. 做题：重型模型优先（见下）。一次调用不要塞太多题——110 题塞进一次调用要 23 分钟才回传；建议每批 20 道题，批批写文件、批批记账。
4. 核验：逐题对教科书出处；公式预渲染后渲染页面查看；导出 PDF；同步云盘。

### 模型优先级（Martin 的铁规矩）

重型优先，其次中档，轻量级（Low 档、豆包、DeepSeek）只作最后手段。

- agy CLI（`~/.local/bin/agy`）：带后缀的模型只接受与后缀完全一致的 `--effort`；3 个 Orchestrator 模型不接受 `--effort`。链顺序示例：Neon XHigh → Neon High → Carbon High → Hydrogen XHigh → Hydrogen High → Orchestrator Argon/Neon/Carbon → 各家 Medium → Low 最后。哪个模型中途 429 立刻换下一个，不许停等。
- Claude（第三方额度，与 Gemini 分开算）：2026-12-03 实测 429 至约 12 月 10 日，不要用；用之前先探活。
- Gemini 网页版 Neon（Google AI Pro 账号）：做题和转录的备用路；长回答不稳定，分段做。

## C. 已做成的例子（本仓库）

1. **电路 邱关源 第 6 版**：仓库 `Xbox123z/circuit-qiu-6th-markdown`，Markdown + 715 张裁图 + zip，Release v1.0。结构先例：单个 `.md` + `images/` + `pages/` + `TEXTBOOK-INDEX.md` + `QA-uncertain.md`。
2. **传热学作业 28 题**：本仓库 `heat-transfer/`，HTML（6,354,309 字节）+ PDF（5,114,356 字节，18 页 A4），公式 MathJax SVG 预渲染，0 个代码框；另有逐字比对报告（28/28 一致）。已同步 Drive。
3. **热工测量 第 3 版**：本仓库。教科书 Markdown（676,042 字节 / 11,315 行 / 293 页，Release v1.0）+ 61 题终版（`homework/homework_solutions_final.html` + `习题61题_完整解答.pdf`，26 页，61/61）+ 110 题终版（`review/review_solutions_final.html` + `复习题110题_完整解答.pdf`，31 页，110/110）。成品均已同步 Drive。
4. **流体力学 第三版 上、下册（丁祖荣）**：本仓库 `fluid-upper/`、`fluid-lower/`，Release v1.2。脚本 OCR 全文 Markdown（上册 13,523 行 / 499,143 字节，下册 9,661 行 / 427,288 字节），各附 QA-uncertain.md（上册 270 条、下册 1,446 条）；完整包 `.zip` 内含全部逐页原图（`pages/`）+ 裁图（`images/`），Markdown 每处图均有页图指示，可完整还原书本信息；两本原书 PDF 在 Release v1.1。Gemini 网页版正按 QA 清单逐页校对，改正进 v1.3。已同步 Drive。
5. **流体力学作业 25 题**：本仓库 `fluid/流体力学作业25题_完整解答.html` + `fluid/流体力学作业25题_完整解答.pdf`（19 页），前半抄题留空白答题区、后半重抄题 + 详细解答，公式预渲染。已同步 Drive。
