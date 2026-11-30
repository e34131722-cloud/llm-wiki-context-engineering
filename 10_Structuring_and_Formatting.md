# 10. 工程實務：結構化排版（XML / Markdown）與 Token 預算管理

> **一句話摘要**：資料挑對了，還得「排整齊」給 AI 看。清楚的結構標籤能防止指令與資料混淆，而 Token 預算管理則確保系統又快又省錢。

## 1. 為什麼排版格式會影響 AI 的理解力？
如果把系統規則、參考文章和使用者問題全部黏成一整陀純文字，AI 很容易搞混「哪一句是你要我遵守的規則、哪一句只是參考文章裡的舉例」（甚至可能引發提示詞注入攻擊 Prompt Injection）。

## 2. 兩大推薦結構化技巧
1. **使用 XML 標籤清楚劃分區塊**：
   這是業界最穩定的做法，讓模型一眼看懂邊界：
   ```xml
   <system_rules>
     你是一位親切的助教，只能根據 wiki_content 裡的事實回答。
   </system_rules>

   <wiki_content source="01_Overview.md">
     Context Engineering 是動態管理 AI 輸入視窗的工程技術...
   </wiki_content>

   <user_question>
     請用一句話解釋什麼是 Context Engineering？
   </user_question>
   ```
2. **善用 Markdown 標題與表格**：
   對於結構化知識（如對比維度、步驟清單），使用 Markdown 標題（`##`）、粗體與表格，能讓模型更準確定位資訊層級。

## 3. Token 預算管理（Token Budgeting）
成熟的系統會為 Context 的每個區塊分配固定的字數上限（預算），避免某一塊失控擠爆其他區塊。例如：
* 系統指令與工具定義：最多佔 **15%**
* 外部檢索知識（RAG / Wiki）：最多佔 **40%**
* 近期對話與草稿本：最多佔 **30%**
* 預留給模型思考與輸出回覆：保留 **15%**

## 相關條目
* 上一篇：[[09_Optimization_Compress_Isolate]]
* 下一篇：[[11_Evaluation_and_Debugging]]
* 系統指令寫法：[[03_System_Instructions]]

## 參考來源 (Ingested Sources)
* Anthropic 官方提示詞與上下文結構化指南 (`https://docs.anthropic.com/`)
* Anthropic Engineering: *Effective context engineering for AI agents* (`https://www.anthropic.com/research/effective-context-engineering-for-ai-agents`)
