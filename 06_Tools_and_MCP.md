# 06. 元件四：工具定義（Tools）、環境狀態與 MCP 協議

> **一句話摘要**：工具讓 AI 從「只會動口」變成「能動手做事」；但工具不是給越多越好，必須精簡定義並提供清楚的當下環境狀態。

## 1. 工具定義（Tool Definitions）也是 Context 的一部分
當我們讓 AI 可以查天氣、讀行事曆或搜尋資料庫時，系統必須把每個工具的「名稱、功能說明、需要哪些參數」寫成說明書放進 Context Window。

**常見地雷：工具過載（Tool Bloat）**
如果一口氣塞給 AI 50 個功能重疊的工具（例如同時有 `search_file`、`find_doc`、`read_wiki`），不只會吃掉大量 Context 空間，還會讓 AI 選擇困難、頻繁呼叫錯工具。好的 Context Engineering 會**只提供當下任務真正需要的精簡工具組**。

## 2. 環境狀態（Environment State）
除了工具，還必須告訴 AI「現在是什麼情況」，例如：
* 目前的真實日期與時間（避免 AI 以為現在還是去年）。
* 使用者目前所在的頁面、開啟的檔案或擁有的權限等級。
* 上一個步驟執行工具後回傳的結果或報錯訊息。

## 3. MCP（Model Context Protocol）如何簡化這一切？
過去每接一個外部軟體（如 Google Drive、GitHub、Slack）都要寫一套專屬的連接程式碼。Anthropic 提出的 **MCP（模型上下文協議）** 就像是「**AI 界的 USB-C 介面**」，用統一的標準讓 AI 系統安全、標準化地存取外部資料來源與工具，大幅降低了建構 Context 管線的維護成本。

## 相關條目
* 上一篇：[[05_Knowledge_RAG]]
* 下一篇：[[07_Context_Rot_and_Lost_in_Middle]]
* 實戰案例：[[12_Use_Cases]]

## 參考來源 (Ingested Sources)
* Anthropic Engineering: *Effective context engineering for AI agents* (`https://www.anthropic.com/research/effective-context-engineering-for-ai-agents`)
* Model Context Protocol 官方文件概念 (`https://modelcontextprotocol.io/`)
