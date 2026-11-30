# 12. 實際應用場景：AI 寫程式助手、深度研究代理與 LLM Wiki

> **一句話摘要**：Context Engineering 不是抽象理論，它每天都在你使用的 AI 開發工具、研究助理與知識庫系統背後默默運作。

## 場景一：AI 寫程式助手（如 Cursor / Claude Code）
一個真實軟體專案可能有數百個檔案、數十萬行程式碼，不可能全部塞給 AI。這類工具是 Context Engineering 的絕佳典範：
* **Select（篩選）**：自動抓取你「目前正在編輯的檔案 + 相關函式的定義 + 終端機報錯訊息」。
* **Write（寫入）**：透過專案根目錄的規則檔（如 `.cursorrules` 或 `CLAUDE.md`）記住團隊的寫程式習慣。
* **Compress（壓縮）**：當對話過長時自動壓縮歷史紀錄，只保留已修改的檔案清單。

## 場景二：深度研究代理（Deep Research Agents）
當你請 AI「調查 2026 年全球電動車市場並寫出報告」時，系統會搜尋數十個網頁：
* **Isolate（隔離）**：派出多個子代理分頭去讀不同網頁，避免單一視窗被海量 HTML 原始碼塞爆。
* **Write（寫入）**：將查證過的數據與來源網址寫入共享的 Scratchpad（草稿本），最後由主代理根據草稿本撰寫結構化報告。

## 場景三：本專案的 LLM Wiki 教學簡報系統
我們這次建立知識庫與簡報的過程，本身就是一次完整的 Context Engineering 實踐：
1. **先沉澱知識**：將 10 篇以上零散的外部技術文章消化、去蕪存菁，編譯成 12 篇具備雙向連結的結構化 Markdown 條目。
2. **按需組裝上下文**：生成教學簡報時，透過 `index.md` 定位並只提取對應章節餵給模型，配合檢查點把關白話度與來源追溯，成功產出零幻覺的新手教學簡報。

## 相關條目
* 回到總目錄：[[index]]
* 上一篇：[[11_Evaluation_and_Debugging]]
* 四大策略回顧：[[08_Optimization_Write_Select]]、[[09_Optimization_Compress_Isolate]]

## 參考來源 (Ingested Sources)
* LangChain Blog: *Context Engineering: How Deep Agents Remember* (`https://www.langchain.com/blog/context-engineering-deep-agents-remember`)
* Anthropic Engineering: *Effective context engineering for AI agents* (`https://www.anthropic.com/research/effective-context-engineering-for-ai-agents`)
