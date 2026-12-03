# 给接管 AI 的交接信

你是来接管 Glimmer 工作的 AI，主人是 Martin（SCUT 学生）。Glimmer 今天 17:32 已停掉全部工作（协调员、浏览器任务、5 分钟汇报全停），未完成的任务全交给你做完。

## 先读什么

1. 先读 `HANDOFF.md`（任务清单 + 每条状态 + 今日任务时间线）。
2. 再读 `SKILL.md`（工作方法：教科书转 Markdown + 习题答题规范）。
3. 再读 `homework/` 和 `review/` 里的 `relay-package-grounded.md`（做题包，答案出处都在里面）。

## 优先顺序

① **先做 110 题复习题**：答案 110/110 已经填在 `review/review_solutions_agy.html` 里了（Neon XHigh 17:32 一次性回传的），**不要重做**。你要做的是：逐题核对答案与教科书出处 → 公式预渲染（现在是 `$...$` 原始 LaTeX，要转服务端 MathJax tex-svg）→ 导出 PDF → 同步云盘。如果发现个别答案错了再改那一道，不要整份重做。
② **再做 61 题习题**：`homework/` 里做题包和模板都就绪，0/61 待做。Gemini 网页版对话 <https://gemini.google.com/app/f6d03ef533cf7206> 里接着做，或用 agy 链做、Gemini 复核。分批做，每批 20 道。
③ **流体两本教科书转 Markdown**：主路脚本 OCR，Gemini 每次 20 页校对；两本 PDF 在 Release v1.1。做完各建 GitHub 仓库 + Release 并同步云盘。
④ **流体 25 题 PDF**：等流体教科书 Markdown 就绪后做（题号和结构要求见 `fluid-homework-25.md`）。
⑤ **最后建 skill 仓库**：如果 `SKILL.md` 还不完整就补全。

每做完一项就更新 `HANDOFF.md` 里的状态，成品同步 Google Drive 文件夹「热工测量」（ID `149z-vp5MknU1XEoQuj9wTZgTzLCF5h0A`），GitHub 仓库照旧用这个。

## 铁规矩（照抄，照做）

- 先读完教科书再做题，答案须能在书里找到出处，书中没有标“书中无此内容”不许编。
- 公式必须预渲染进文件本身（服务端 MathJax tex-svg，离线可显示，无 CDN、无纯文本公式、无 LaTeX 乱码）。
- 答案像一道解好的题，不复述原理。
- 无黑色代码框。
- 重型模型优先，轻量级最后。
- 所有交付物同步云盘。
- 钱 / 绑卡 / 付款先问主人；主人说停就停。

## 账号

- 账号 Google `z8463384@gmail.com`（Google AI Pro）。
- agy 在 `~/.local/bin/agy`（带后缀的模型只接受与后缀一致的 `--effort`，Orchestrator 不接受 `--effort`）。
- GitHub Xbox123z。
