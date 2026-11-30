# 08. 優化策略（上）：寫入（Write）與篩選（Select）

> **一句話摘要**：面對上下文塞爆的問題，LangChain 歸納出四大管理心法（Write / Select / Compress / Isolate）。本篇介紹前兩招：把筆記「寫出去」與只把重點「篩進來」。

## 1. 策略一：寫入（Write）—— 把資訊存到視窗外面
不要什麼都留在對話紀錄裡！讓 AI 把龐大的中間產物、研究筆記或進度清單「寫出」到外部儲存空間：
* **工作草稿本（Scratchpad）**：在執行 20 步的任務時，讓 AI 把每一步的結論寫進一個 `notes.md` 檔案中，主對話視窗保持乾淨。
* **長期記憶庫**：將對話中發現的重要事實（例如使用者的專案名稱、設計規範）寫入外部資料庫或本專案的 LLM Wiki，下次開啟新對話時就能直接取用。

## 2. 策略二：篩選（Select）—— 只挑選最相關的放進視窗
資訊存到外面後，下一個關鍵是「**精準拉取**」，只把當下任務真正需要的片段放進 Context Window：
* **檢索與重排序（RAG + Reranking）**：先從知識庫撈出 20 篇候選段落，再用輕量級排序模型挑出相關度最高的前 3 篇交給主模型。
* **動態工具篩選**：根據使用者的問題類型，只載入該領域相關的 3～5 個工具定義，藏起其他無關工具。
* **按章節讀取 Wiki**：例如製作簡報第 4 頁時，只將 `04_Memory_Architecture.md` 餵給 AI，而不把整套 12 篇 Wiki 全塞進去。

## 相關條目
* 上一篇：[[07_Context_Rot_and_Lost_in_Middle]]
* 下一篇：[[09_Optimization_Compress_Isolate]]
* 對應元件：[[04_Memory_Architecture]]、[[05_Knowledge_RAG]]

## 參考來源 (Ingested Sources)
* LangChain Blog: *Context Engineering for Agents* (`https://www.langchain.com/blog/context-engineering-for-agents`)
