# 04. 元件二：短期記憶、長期記憶與工作草稿本（Scratchpad）

> **一句話摘要**：為了讓 AI 在漫長對話或跨天任務中不會「金魚腦」，工程師會把記憶拆分成短期對話、工作草稿本與長期檔案三層來管理。

## 1. 為什麼不能把所有歷史紀錄都留著？
如果每次對話都把過去一萬句聊天紀錄原封不動塞進視窗，很快就會撞到視窗上限，而且費用會暴增、AI 還會被舊話題干擾。因此需要設計分層的記憶系統。

## 2. AI 記憶的三種層次
1. **短期記憶（Short-term Memory）**
   * **內容**：目前這一輪對話的近期訊息（Chat History）。
   * **特性**：直接放在 Context Window 裡面，讀取最快，但容量有限，對話一結束或視窗滿了就會被清理或壓縮。
2. **工作草稿本（Scratchpad / Working Memory）**
   * **內容**：AI 在執行複雜多步驟任務（例如寫報告、除錯）時，用來記錄「目前做到第幾步、已經確認哪些事實、待辦清單」的暫存筆記。
   * **特性**：通常存在外部檔案或獨立變數中，不佔用主對話視窗，需要時再讀取，是深度代理（Deep Agents）防呆的關鍵。
3. **長期記憶（Long-term Memory）**
   * **內容**：跨對話永久保留的知識，包含：
     * **語意記憶（Semantic）**：使用者的偏好與事實（例如「使用者習慣看繁體中文、偏好條列式」）。
     * **情節記憶（Episodic）**：過去成功解決某類問題的經驗範例。
     * **程序記憶（Procedural）**：經過微調與修正後的最佳作業流程（例如我們不斷優化的系統指令）。

## 3. 記憶管理的核心挑戰
重點不在於「記住越多越好」，而在於**遺忘與更新**——當使用者的偏好改變或舊專案已結案時，系統必須懂得覆蓋過時記憶，避免新舊資訊打架。

## 相關條目
* 上一篇：[[03_System_Instructions]]
* 下一篇：[[05_Knowledge_RAG]]
* 優化策略：[[08_Optimization_Write_Select]]

## 參考來源 (Ingested Sources)
* LangChain Blog: *Context Engineering: How Deep Agents Remember* (`https://www.langchain.com/blog/context-engineering-deep-agents-remember`)
* LangChain Blog: *Context Engineering for Agents* (`https://www.langchain.com/blog/context-engineering-for-agents`)
