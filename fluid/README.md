# 流体力学（丁祖荣 第 3 版）— 转制工作区

## 两本 PDF（不要 commit 进 git）

- 上册《流体力学第三版上册（丁祖荣）》：54.8 MB / 266 页。
- 下册《流体力学第三版下册（丁祖荣）》：102.6 MB / 299 页。
- 两本都在本仓库 **Release v1.1** 的资产里（下册 102.6 MB 超 git 单文件 100 MB 上限，只能放 Release 资产；Release 资产上限 2 GB）。资产文件名（注意：gh 上传中文文件名会变成 `default.pdf`，所以改用了英文名）：
  - 上册：`fluid-mechanics-vol1-upper.pdf`（54,787,514 字节）— <https://github.com/Xbox123z/thermal-measurement-instruments-3rd-markdown/releases/download/v1.1/fluid-mechanics-vol1-upper.pdf>
  - 下册：`fluid-mechanics-vol2-lower.pdf`（102,645,322 字节）— <https://github.com/Xbox123z/thermal-measurement-instruments-3rd-markdown/releases/download/v1.1/fluid-mechanics-vol2-lower.pdf>
- 云盘文件夹「热工测量」（ID `149z-vp5MknU1XEoQuj9wTZgTzLCF5h0A`）里也有同名文件。

## 转制进度（截至 2026-12-03 17:32）

- Gemini 转录稿：上册 PDF 第 1–59 页（`neon-transcription-p1-59.md`；对话一 `app/8e898a169e802e86` 是 1–40 页，对话二 `app/531af67fcaca5e56` 是 41–60 页，第 60 页尾部未完成）。注意：Gemini 会把正文截断成“……”，只算转录稿，不能当逐字复本；公式表格基本完整。
- 脚本 OCR：下册 skeleton 5,395 行（`lower/流体力学第三版下册-丁祖荣.md`）+ QA + 索引；上册 132 个 TSV（截至 17:32 实测）+ 266 页图，骨架 .md 尚未组装；下册 ocr/tsv 230 个，299 页图。
- 565 张页图未传进仓库（臃肿且可从 PDF 再生）。

## 接管方法

主路脚本 OCR（tesseract → TSV → 组装 → QA，照热工教科书的路子）；Gemini 网页版每次 20 页作校对（不要一次发整本，565 页塞不进一次会话；30 页一段会回滚消失）。做完后各建 GitHub 仓库 + Release 并同步云盘。详见仓库根目录 `SKILL.md` 第 A 节和 `HANDOFF.md` ⑤。

## 目录

- `neon-transcription-p1-59.md` — Gemini 转录稿（上册 1–59 页）
- `upper/` — 上册 OCR 底本（TEXTBOOK-INDEX.md、NOTES.md、README.md；骨架 .md 待组装）
- `lower/` — 下册 OCR 底本（skeleton .md、QA-uncertain.md、TEXTBOOK-INDEX.md、NOTES.md、README.md）
