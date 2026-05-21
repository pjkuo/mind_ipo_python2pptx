此版本核心變更
1. 心智圖 — 保持原本萃取（不變）
依檔案格式取圖片：PNG/JPG 直接嵌入、PDF 渲染第一頁、DOCX 抽 word/media/ 第一張圖。
2. IPO 架構表 — 萃取或自動生成
萃取優先（與之前相同）：XLSX/CSV → SheetJS、DOCX → Mammoth 偵測表格、PNG/JPG → 嵌入
自動生成（新增）：如果 IPO 檔案無法解析成表格，自動從 Python 程式分析結果生成 IPO 表，欄位為「模組 / Input / Process / Output」。投影片會顯示「本表由 Python 程式分析自動生成」副標。
3. Python 程式碼 — 不再貼原始碼，改成模組 IPO 摘要
新的 analyzeCode() 用 regex 解析 Python，提取：
