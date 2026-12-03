# 交接清单 HANDOFF — 热工测量 / 流体力学（2026-12-03 17:32 停工快照）

> 交接说明：Glimmer 于 2026-12-03 17:32 停掉全部工作（协调员子代理、两个 Gemini 浏览器任务、5 分钟进度汇报定时任务全部停止）。以下全部任务交给接管的 AI 做完。先读本文件，再读 `FOR-NEXT-AI.md`，再读 `SKILL.md`，再读 `homework/` 与 `review/` 里的 `relay-package-grounded.md`。
>
> 本文件数字均为 17:32 实测（文件大小、行数、占位符计数、进度日志），未编造。唯一与 17:33 快照不同处：③ 复习题——快照记 0/110，实测文件里 110/110 答案已填（见③说明）。

## 任务清单

### ① 热工测量教科书 → Markdown ✅ 完成

- 定稿：`热工测量及仪表-第3版.md`，676,042 字节 / 11,315 行 / 293 页 / 79 张图（65 裁图 + 14 内嵌）/ ~1,065 个 LaTeX 块 / 50 张表。
- `QA-uncertain.md`：553 项（522 公式不确定 + 31 表未还原），覆盖 201 页。
- GitHub：本仓库，Release v1.0 已发（.md + .zip 资产）。
- Drive：.md ID `1O5qM1BsnzzS6K-uH7wRXE6-kfBztT7DQ`；.zip ID `1-MT0eTFk4gDvPGdLydSEcjljld_-260I`（文件夹「热工测量」`149z-vp5MknU1XEoQuj9wTZgTzLCF5h0A`）。
- 剩余：无。QA 里的 553 项存疑点可由接管 AI 用重型模型复核（不强求）。

### ② 习题（学生作业）61 题 ⏳ 未做题 0/61

- 源文件：`homework/习题（学生作业）.doc`（61 题：概念 38、计算 21、判断 2；11 章；6 张图）。
- Grounding 完成：58/61 已定位出处，2 待核实（6-4、8-7，题干措辞书中未找到、章节已定位），1 书中无此内容（3-3 Rθ 基准温度）。
- 做题包：`homework/relay-package-grounded.md`（75,773 字节）+ `.txt` 副本；模板 `homework_template.html`；待填 `homework_solutions_agy.html`（61 个 AGY-ANSWER 占位，实测 0 填，与模板文件大小完全一致）。
- 进展：Gemini 网页版 Neon 做题任务已于 17:32 关掉，对话 <https://gemini.google.com/app/f6d03ef533cf7206>（教科书冻结版已上传，答案未回传）；agy 链复核待接管。
- 接管方法：按 `FOR-NEXT-AI.md` 顺序②做；先读 relay 包，逐题在教科书里找出处再写答案；做完填进 `homework_solutions_agy.html` 的副本，预渲染公式，出 HTML+PDF，同步云盘。

### ③ 复习题 110 题 ⏳ 答案已填 110/110，待核验 + 预渲染 + 出 PDF

- 源文件：`review/复习题 (1).pdf`（扫描版，8 页 A4，300 dpi 彩图；110 题：判断 34、填空 28、简答 30、计算 18）。
- Grounding 完成：109/110 已定位，1 待核实（三-25 孔板与调节阀相对位置），4 项含“书中无此内容”子项。
- 做题包：`review/relay-package-grounded.md`（92,399 字节）；模板 `review_template.html`；答案文件 `review/review_solutions_agy.html`。
- ⚠️ **重要更正（与 17:33 快照不同）**：快照记 0/110，是按 17:27 的进度记的（当时调用还在推理、未写文件）。实测 17:32 文件：110 个 prob-block 全部有解答，sol-area 正文长度 1075–2152 字（中位数 1619 字），判断 34/34、填空 28/28、简答 30/30、计算 18/18；抽查均有真实内容和书中出处（如“出处：第一章一、二，书 p1”）。Neon XHigh 单次调用 17:08:39–17:32（约 23 分钟）一次性回传全部答案，进度日志 17:32 记了四-1～四-18；调用中断时答案已写入文件，未丢失。
- 剩余工作（**不要重做 110 题**）：①逐题核对答案与教科书出处（relay 包里有每题出处）；②公式预渲染（当前是 `$...$` 原始 LaTeX，需转服务端 MathJax tex-svg）；③导出 PDF；④HTML+PDF 同步云盘；⑤做 61 题时顺带复核。
- Claude Opus/Sonnet 429 至约 12 月 10 日（报错 `Resets in 162h55m57s`），不要用。

### ④ 学习 skill 仓库 ⏳ 本次交接内完成（SKILL.md 已建在本仓库）

- `SKILL.md` + 本 README 已写入本仓库：教科书 PDF→Markdown 工作流 + 习题答题规范，附三个已做成的例子。
- 剩余：接管 AI 若发现 SKILL.md 有缺漏就补全。Martin 原令是“三份 Markdown 建库后再建 skill 仓库”——流体两本 Markdown 尚未建库，skill 先以本仓库的 SKILL.md 为准。

### ⑤ 流体力学两本教科书 → Markdown ⏳ 部分完成

- 两本 PDF：上册《流体力学第三版上册（丁祖荣）》54.8 MB / 266 页；下册 102.6 MB / 299 页。都在本仓库 Release v1.1 资产里（不要 commit 进 git，下册超 100 MB 上限会被拒），Drive 文件夹「热工测量」里也有。
- Gemini 转录稿：上册 PDF 第 1–59 页（`fluid/neon-transcription-p1-59.md`；对话一 `app/8e898a169e802e86` 是 1–40 页，对话二 `app/531af67fcaca5e56` 是 41–60 页，第 60 页尾部未完成）。注意：Gemini 会把正文截断成“……”，只算转录稿，不能当逐字复本；公式表格基本完整。
- 脚本 OCR 骨架：下册 skeleton 5,395 行（`fluid/lower/流体力学第三版下册-丁祖荣.md`）+ QA-uncertain.md + TEXTBOOK-INDEX.md；上册 132 个 TSV（截至 17:32 实测；16:21 停机时 60 个）+ 266 页图，骨架 .md 尚未组装；下册 ocr/tsv 230 个（截至 17:32 实测），299 页图。565 张页图未传进仓库（臃肿且可从 PDF 再生）。
- 接管方法：主路脚本 OCR（tesseract → TSV → 组装 → QA，照热工教科书的路子）；Gemini 网页版每次 20 页作校对（不要一次发整本，565 页塞不进一次会话；30 页一段会回滚消失）。做完后各建 GitHub 仓库 + Release 并同步云盘。

### ⑥ 流体力学作业 PDF（25 题）⏳ 暂挂

- 题号（见 `fluid-homework-25.md`）：B1: BP1.3.2、BP1.3.8；B2: BP2.1.1、BP2.4.1、BP2.5.5；B3: BP3.1.2、BP3.1.4、BP3.6.1、BP3.7.8；B4: BP4.2.4、BP4.3.4、BP4.4.3、BP4.4.5、BP4.4.6、BP4.4.7、BP4.5.2；B5: BP5.2.6；C1: CP1.4.1、CP1.4.3、CP1.5.2、CP1.6.1；C3: CP3.4.2、CP3.6.4、CP3.9.4；C4: CP4.4.1（共 25 道）。
- PDF 结构：前半抄题目原文、每题留空白答题区；后半重抄题目、每题跟详细解答，公式预渲染、认真作图。
- 顺序：热工任务做完之后、流体教科书 Markdown 就绪后做；做题前先读完流体教科书，答案须有书中出处。
- 暂挂原因：16:25 派出的逐字转录 + 裁图提取步骤被安全分类器移除，已令停、不重派；接管 AI 自行决定提取方式（可从流体 Markdown 里抄题，或用脚本 OCR 裁图）。

### ⑦ 传热学作业 28 题 ✅ 完成（今天）

- 成品：`heat-transfer/传热学作业解答_第2-6章.html`（6,354,309 字节）+ `.pdf`（5,114,356 字节，18 页 A4）。
- 已上传 Drive（HTML ID `19AO6I9uVxlVg8g3V0_oVOBA2ni_dG2KB`，PDF ID `1wn8K8GijMqHUjkDc8p8ZRzPmMaLMhG9F`）。
- 唯一未完：28 道题逐字比对（重点 3-6 印误注释），Martin 已令先不用做。不要擅自复活。

### ⑧ 进度汇报定时任务 ✅ 已停（17:32）

- cron `thermal-measurement-progress-10min` 已删除；协调员子代理已停；两个 Gemini 浏览器任务已关。接管后由新 AI 自行安排汇报。

## 今日任务时间线（2026-12-03）

| 时间 | 任务 / 决定 | 当时状态 | 现在状态（17:32） |
|---|---|---|---|
| 14:37 | 热工测量三件任务：①教科书转 Markdown ②两份习题各做完整解答（HTML+PDF）③新建学习 skill 仓库 | 已下令，协调员开工 | ①完成；②61 题 0/61、110 题答案已填待核验；③SKILL.md 已建在本仓库 |
| 14:41 | 模型优先级铁规矩：重活优先重型模型，不到万不得已绝不用轻量级 | 已立规矩 | 生效中（见关键规则） |
| 14:49 | 做题模型初定：Gemini 网页版 Neon，中档思考强度 | 计划 | 已改（见 16:30/16:37/16:41） |
| 14:51 | 流体两本教科书追加：各转 Markdown，各建仓库 + Release 并同步云盘 | 已下令，盯文件夹等上传 | 进行中（⑤部分完成） |
| 15:08 | 做题铁规矩：先读完教科书再做题，答案须有书中出处，书中没有标“书中无此内容”不许编 | 已立规矩 | 生效中 |
| 16:25 | 流体作业 PDF 25 题 | 已下令 | 暂挂（⑥） |
| 16:30 | 计划变更：①热工教科书 Markdown 一完成立马用 agy 做两份习题 ②流体两本改走 Gemini 网页版 Neon ③三份 Markdown 由 Glimmer 上传 GitHub；脚本版流体转换员停掉、CPU 让给热工 OCR | 已执行 | ①110 题答案已填、61 题未做；②Gemini 只转了 59 页后停；③热工已建库，流体未建库 |
| 16:37 | 做题模型再定：优先 agy 里的 Claude（Opus 5.5 High → Sonnet 5.5 High），约 17:03 重置后用；收尾顺序：先三份 Markdown 建库、再做 skill | 计划 | Claude 重置未兑现（429 至约 12 月 10 日）；收尾顺序仍有效 |
| 16:41 | 做题方式再改：agy 全部模型排成一条链一个一个试，做完一份能交的就停 | 已下令 | 链已改道到 Neon XHigh；110 题答案已填（③） |
| 17:11 | 五分钟汇报一次、加急 | 已执行（cron 从 10 分钟改为 5 分钟） | 已停（⑧，17:32 删除） |
| 17:13 | 卡住就绕、不许干等 | 已下令 | 绕法已执行：流体 OCR 重启 + Gemini 任务换环境继续；后者卡在 Google 两步验证（需手机点“是”） |
| 17:31 | 交接令：全部传 GitHub、让其他 AI 接管 | 已下令 | 执行中（本仓库 + 本文件） |

## 账号与额度

- Google 账号 `z8463384@gmail.com`（Google AI Pro；Gemini 网页版 Neon；Arena.ai 同账号登录）。
- agy CLI：`~/.local/bin/agy`（版本 1.5.17）。模型档位规则：带后缀的模型只接受与后缀完全一致的 `--effort`（如 `gemini-4-neon-xhigh` 只接受 `--effort xhigh`）；3 个 Orchestrator 模型不接受 `--effort`。省略 `--effort` 按后缀档位跑。
- 额度（17:16 实测）：agy Gemini 14 个模型全活着（Neon XHigh/High/Medium/Low、Carbon High/Medium/Low、Hydrogen XHigh/High/Medium/Low、Orchestrator Neon/Carbon/Argon），Gemini 五小时额度仍 100%。Claude（第三方额度）Opus/Sonnet 429，报错 `Resets in 162h55m57s`（约 12 月 10 日重置），不要用。
- Drive 文件夹「热工测量」：`149z-vp5MknU1XEoQuj9wTZgTzLCF5h0A`。
- GitHub：Xbox123z；本仓库 <https://github.com/Xbox123z/thermal-measurement-instruments-3rd-markdown>。

## 关键规则（Martin 立的，照做）

1. 教科书优先：先读完教科书再做题；每个答案都要能在书里找到出处（定义、公式、数值、分度表、附录表）；疑难先翻书核实不许猜；书中没有的标明“书中无此内容”，不许编。
2. 公式必须预渲染进文件本身（服务端 MathJax tex-svg），离线可显示、无脚本加载；不要在聊天里输出纯文本公式，不要用 CDN 加载 MathJax，不要留 LaTeX 乱码。
3. 答案像一道解好的题：少量代入公式 + 几句结论，不复述原理；认真作图；题目原文和教材插图忠实还原。
4. 无黑色代码框（他读答案，不读代码）。
5. 模型优先级：重型优先，其次中档，最后才是轻量级（Low 档、豆包、DeepSeek）。
6. 所有交付物同步 Google Drive；新交付物完成后即同步。
7. 钱、绑卡、付款：先问主人。主人说“停 / 不做 / 先不 / 跳过”：一句话接受，不争辩、不复活。
8. 汇报直接干练，只给结论和证据；不知道就直说。

## 文件地图（本仓库）

- `HANDOFF.md` — 本文件（任务清单 + 时间线）
- `FOR-NEXT-AI.md` — 写给接管 AI 的交接信（先读这个）
- `SKILL.md` — 工作方法（教科书转 Markdown + 习题答题规范）
- `docs/progress-log-2026-12-03.md` — 今天的流水账（progress.md 原样）
- `热工测量及仪表-第3版.md` / `.zip` / `pages/` / `images/` — 教科书定稿（Release v1.0）
- `homework/` — 61 题做题包 + 模板 + 待填答案 HTML + 源文件 .doc
- `review/` — 110 题做题包 + 模板 + 已填答案 HTML（待核验 / 预渲染 / 出 PDF）+ 源文件 .pdf
- `fluid/` — 流体两本：转录稿、OCR 骨架、QA、索引；两本 PDF 在 Release v1.1 资产
- `fluid-homework-25.md` — 流体 25 道题号 + PDF 结构要求
- `heat-transfer/` — 传热学 28 题成品 HTML+PDF

## 附录：页码换算与核实结论

- 热工教科书：PDF 页 = 书页 + 7（全文通用）。
- 附录确有分度表 I-2～I-12（S 在书 p262、K p263、E p264，以扫描原图核实）；复习卷上的 S 表异常值是原卷印误，以教科书为准（1310℃→13.280，1410℃→14.494，880℃→8.226）。
- 复习计算 Q17：λ = 0.66 μm（书 p104，式 7-13），不是 0.65。t 分布表 = 书表 2-2（p16；ν=4，α=0.01 → 4.60）。
- 习题疑点已裁决：7-2 “电压”是“表压”印误（书 p119–120）；3-4 “热电偶”是“热电阻”印误；“便送器/开放器”是“变送器/开方器”印误。
