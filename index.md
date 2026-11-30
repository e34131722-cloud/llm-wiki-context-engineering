# Context Engineering LLM Wiki 總目錄

歡迎來到 **Context Engineering（上下文工程）** 知識庫。本 Wiki 採用「先討論架構、後分批 Ingest 資料」的流程建立，收錄 **12 篇核心條目**，涵蓋基礎概念、四大組成元件、常見痛點、優化策略、除錯評估與實務應用。

---

## 🧭 新手建議閱讀路徑

### 第一階段：建立直覺與核心觀念
* [[01_Overview]] — 什麼是 Context Engineering？（實習生辦公桌比喻與核心定義）
* [[02_Prompt_vs_Context]] — 為什麼大家改聊 Context Engineering？（與 Prompt Engineering 的差異）

### 第二階段：拆解上下文的四大積木
* [[03_System_Instructions]] — 系統指令（System Instructions）與「適中高度」原則
* [[04_Memory_Architecture]] — 記憶系統：短期記憶、長期記憶與工作草稿本（Scratchpad）
* [[05_Knowledge_RAG]] — 外部知識檢索（RAG）與動態資料注入
* [[06_Tools_and_MCP]] — 工具定義（Tools）、環境狀態與 MCP 標準協議

### 第三階段：避開常見災難與掌握四大優化策略
* [[07_Context_Rot_and_Lost_in_Middle]] — 上下文腐化（Context Rot）與大海撈針失靈（Lost in the Middle）
* [[08_Optimization_Write_Select]] — 管理策略（上）：寫入（Write）與篩選（Select）
* [[09_Optimization_Compress_Isolate]] — 管理策略（下）：壓縮（Compress）與隔離（Isolate）
* [[10_Structuring_and_Formatting]] — 工程實務：XML / Markdown 結構化排版與 Token 預算管理

### 第四階段：品質把關與實戰案例
* [[11_Evaluation_and_Debugging]] — 如何評估、測試與除錯上下文品質
* [[12_Use_Cases]] — 實際應用場景：AI 寫程式助手、深度研究代理與 LLM Wiki 系統

---

## 📋 系統維護紀錄
* [[log]] — 外部資料 Ingest 紀錄與知識庫修訂日誌
