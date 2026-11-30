# 05. 元件三：外部知識檢索（RAG）與動態資訊注入

> **一句話摘要**：RAG（檢索增強生成）就像給 AI 一張圖書館借書證，讓它在回答問題前先去資料庫翻找最相關的幾頁資料，再根據那些資料作答。

## 1. 為什麼需要 RAG（Retrieval-Augmented Generation）？
AI 模型的訓練資料有截止日期，且不可能看過你電腦裡的私人筆記或公司的內部文件。與其花大錢重新訓練模型，更實際的做法是在提問當下，**動態把相關的外部文件段落放進 Context 裡**。

## 2. 新手秒懂 RAG 三步驟（圖書館比喻）
1. **切分與建檔（Indexing）**：把厚重的 PDF 或網頁切分成一段段小卡片，並建立主題索引目錄。
2. **精準檢索（Retrieval）**：當使用者提問時，系統先去索引目錄找出「最相關的前 3～5 張卡片」。
3. **注入生成（Generation）**：把這幾張卡片連同問題一起交給 AI，並要求它「請根據這些參考資料回答」。

## 3. 從「傳統 RAG」到「Just-in-Time（即時按需）檢索」
傳統做法是把資料預先切碎後靠語意相似度撈取，有時會漏掉關鍵前後文。在最新的 Context Engineering 實務中，越來越多系統採用 **混合策略（Hybrid / Just-in-Time）**：
* 先給 AI 一份精簡的「檔案目錄（例如本專案的 `wiki/index.md`）」。
* 讓 AI 自己判斷需要哪份檔案，再主動呼叫工具把整篇精煉過的 Wiki 條目讀進來。這也是 Andrej Karpathy 提倡 LLM Wiki 的核心精神之一。

## 相關條目
* 上一篇：[[04_Memory_Architecture]]
* 下一篇：[[06_Tools_and_MCP]]
* 篩選策略：[[08_Optimization_Write_Select]]

## 參考來源 (Ingested Sources)
* Anthropic Engineering: *Effective context engineering for AI agents* (`https://www.anthropic.com/research/effective-context-engineering-for-ai-agents`)
* Elasticsearch Labs: *Context engineering vs. prompt engineering* (`https://www.elastic.co/search-labs/blog/context-engineering-vs-prompt-engineering`)
