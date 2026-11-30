# LLM Wiki 更新與 Ingest 日誌 (Log)

本檔案記錄知識庫從架構設計、分批匯入（Ingest）外部文章，到品質檢查與簡報同步的完整歷程。

| 批次 | 動作類型 | 匯入來源 / 執行內容 | 更新目標檔案 | 檢查結果與修正 |
| :--- | :--- | :--- | :--- | :--- |
| **Batch 0** | 架構討論 | 與 AI 確立 4 大階段、12 篇條目架構，定位為「完全新手友善」。 | `index.md` | 排除過多數學推導，保留白話比喻與對照表。 |
| **Batch 1** | Ingest #1–#2 | 匯入 Anthropic《Effective context engineering for AI agents》與 Elasticsearch Labs《Context engineering vs. prompt engineering》。 | `01_Overview.md`, `02_Prompt_vs_Context.md`, `03_System_Instructions.md` | 補入「適中高度（Goldilocks Zone）」原則，並以實習生比喻簡化定義。 |
| **Batch 2** | Ingest #3–#5 | 匯入 LangChain《Context Engineering for Agents》、《How Deep Agents Remember》與 Mem0 記憶架構概念。 | `04_Memory_Architecture.md`, `08_Optimization_Write_Select.md`, `09_Optimization_Compress_Isolate.md` | 拆分「記憶類型」與「Write / Select / Compress / Isolate」四大策略，避免單頁過長。 |
| **Batch 3** | Ingest #6–#7 | 匯入 RAG 檢索最佳實務與 Anthropic MCP（Model Context Protocol）官方概念。 | `05_Knowledge_RAG.md`, `06_Tools_and_MCP.md` | 檢查點 A 攔截了過深奧的 HNSW 向量索引名詞，改寫為「圖書館目錄檢索」比喻。 |
| **Batch 4** | Ingest #8–#9 | 匯入 iT 邦幫忙《從 Context Window 到 Lost in the Middle》與 Liu et al. (2023) 論文核心發現。 | `07_Context_Rot_and_Lost_in_Middle.md`, `10_Structuring_and_Formatting.md` | 加入 U 型注意力曲線說明與 XML 標籤分隔範例。 |
| **Batch 5** | Ingest #10–#11 | 匯入 LLM 系統可觀測性（Observability）與 AI Coding Agent（Cursor / Claude Code）實務案例。 | `11_Evaluation_and_Debugging.md`, `12_Use_Cases.md` | 確認所有條目皆具備 `[[雙向連結]]` 與清楚的來源出處。 |
| **Final** | 簡報同步 | 依據 `wiki/` 內容生成互動式教學簡報 `index.html`。 | `index.html` | 檢查點 B 核對每頁簡報均標註對應 Wiki 檔案，無外部幻覺。 |
