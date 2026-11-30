# 09. 優化策略（下）：壓縮（Compress）與隔離（Isolate）

> **一句話摘要**：除了寫入與篩選，工程師還會透過「壓縮冗長歷史」與「拆分子代理隔離視窗」，確保 AI 在長達數小時的任務中依然頭腦清醒。

## 1. 策略三：壓縮（Compress / Compaction）—— 濃縮精華、丟棄廢話
當對話或工具回傳結果越來越長時，主動為視窗「瘦身」：
* **對話摘要壓縮（Summarization / Compaction）**：當視窗使用率達到上限的 70%～80% 時，觸發一次總結，將前面 30 輪對話濃縮成一段「關鍵決策、待解決問題與已完成項目」的精簡摘要，再開啟乾淨的下一段對話。
* **修剪工具輸出（Trimming）**：AI 呼叫搜尋引擎或讀取網頁後，常常會回傳上萬字包含廣告與導覽列的原始碼。系統應先過濾掉無關雜訊、只保留正文段落再送進主視窗。

## 2. 策略四：隔離（Isolate）—— 分工合作、互不干擾
不要讓單一個 AI 視窗扛下所有雜事！透過**多代理架構（Multi-Agent / Sub-agents）**將上下文隔離開來：
* **主代理（Orchestrator）**：只負責規劃大方向與彙整最終結果，視窗非常乾淨。
* **子代理（Sub-agents）**：每個子代理各自擁有獨立的小型 Context Window。例如子代理 A 專門去讀 10 篇網頁並吐出 200 字重點；子代理 B 專門負責寫程式碼與除錯。子代理過程中的大量草稿與報錯訊息都會被「隔離」在各自視窗裡，完全不會污染主代理。
* **沙盒執行（Sandboxing）**：將龐大的資料表交給 Python 執行環境處理，只把最終計算出來的幾個數字回傳給 AI。

## 相關條目
* 上一篇：[[08_Optimization_Write_Select]]
* 下一篇：[[10_Structuring_and_Formatting]]
* 實戰案例：[[12_Use_Cases]]

## 參考來源 (Ingested Sources)
* LangChain Blog: *Context Engineering for Agents* (`https://www.langchain.com/blog/context-engineering-for-agents`)
* Anthropic Engineering: *Effective context engineering for AI agents* (`https://www.anthropic.com/research/effective-context-engineering-for-ai-agents`)
