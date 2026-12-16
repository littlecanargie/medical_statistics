# 醫用生物統計學

本 repo 為我在國立清華大學講授 **生物統計** 課程所用教材的 LaTeX 原始碼。該課程專為學士後醫學系一年級學生設計。如果您只想閱覽教材而不需要 LaTeX 原始碼，請前往 **pdf** 資料夾。

## 編譯

以 XeLaTeX 編譯 `Biostatistics.tex`（需執行兩次以產生目錄與頁碼），已在 TeX Live 2023 與 2026 測試，只需 TeX Live 內附的自由套件與字型。

中文字型優先使用以下自由字型（Debian/Ubuntu 套件：`fonts-arphic-uming`、`fonts-arphic-ukai`、`fonts-cwtex-heib`、`fonts-wqy-microhei`）；若系統未安裝，會自動改用 TeX Live 內附的文鼎字型（arphic-ttf），粗體則以程式加粗代替，版面會略有不同。
