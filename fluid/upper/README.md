# 流体力学（第三版）上册 Markdown 版

丁祖荣 编著，高等教育出版社。扫描版 PDF（266 页）逐页 OCR 转写。

- `流体力学第三版上册-丁祖荣.md`：全书 Markdown（266 页，N 张裁图）
- `pages/`：266 张整页原图（200 DPI 渲染，每页末尾附图以便对照）
- `images/`：从原页裁切的插图（`fig_p<页码>_<序号>.png`）
- `TEXTBOOK-INDEX.md`：章节索引、附录表清单、关键定义与公式位置
- `QA-uncertain.md`：OCR 不确定的公式与低置信度页（留待重型模型复核，未编造补全）
- `NOTES.md`：转换管线、抽查记录与已知局限

转换方式：`pdftoppm -r 200` 渲染 + `tesseract chi_sim+eng --psm 3 --oem 1` OCR，
公式转 LaTeX（行间 `$$...$$`），表格因 OCR 列对不齐以原文行保留。

注意：PDF 本身每页仅含 1 张整页扫描图（`pdfimages -list` 核实，共 266 张），
无独立内嵌插图；`images/` 的裁图由页面图像分析切出。
