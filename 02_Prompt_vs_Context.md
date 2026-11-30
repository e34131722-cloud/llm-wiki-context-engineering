# 02. 演進與對比：Prompt Engineering vs. Context Engineering

> **一句話摘要**：Prompt Engineering 關心的是「你怎麼跟 AI 說話」；Context Engineering 關心的是「AI 在聽你說話之前，桌上已經擺好了哪些資料與工具」。

## 1. 兩者不是取代關係，而是包含關係
很多新手會誤以為有了 Context Engineering，就不需要學 Prompt Engineering 了。其實 **Prompt（提示詞）本身就是 Context（上下文）的一部分**。
* 在早期單輪對話時代，我們把所有規則與資料都手動寫在同一段 Prompt 裡。
* 在現代多輪、多工具的 AI 系統中，資訊來源變得極為龐大且動態，工程師需要設計整套「資訊管線（Pipeline）」來決定每次要塞進什麼資料，這就是從 Prompt 升級到 Context 的核心轉折。

## 2. 核心差異對照表

| 比較維度 | Prompt Engineering（提示詞工程） | Context Engineering（上下文工程） |
| :--- | :--- | :--- |
| **關注焦點** | 單次指令的措辭、語氣、範例（Few-shot） | 整個系統的資訊供給、過濾、記憶與工具架構 |
| **維護方式** | 偏向人工靜態撰寫、反覆試錯微調 | 偏向程式化動態組裝、依當下任務即時篩選 |
| **實習生比喻** | 教實習生「這封信要怎麼寫才夠禮貌」 | 幫實習生準備好「規章、客戶檔案與查詢系統」 |
| **主要解決痛點** | AI 聽不懂需求、輸出格式不對、語氣不符 | AI 缺乏背景知識、長任務失憶、資訊過載與成本飆升 |
| **適用場景** | 單次文案生成、翻譯、簡單摘要 | AI 客服、寫程式助手、深度研究代理、企業知識庫 |

## 3. 一個簡單的判斷法則
當 AI 回答得不夠好時，你可以問自己兩個問題：
1. **「是我沒講清楚規則嗎？」** → 屬於 **Prompt Engineering** 問題。
2. **「是 AI 根本沒看到關鍵資料，或是我塞了太多雜訊害它分心嗎？」** → 屬於 **Context Engineering** 問題。

## 相關條目
* 上一篇：[[01_Overview]]
* 下一篇：[[03_System_Instructions]]
* 常見痛點：[[07_Context_Rot_and_Lost_in_Middle]]

## 參考來源 (Ingested Sources)
* Elasticsearch Labs: *Context engineering vs. prompt engineering* (`https://www.elastic.co/search-labs/blog/context-engineering-vs-prompt-engineering`)
* LangChain Blog: *The rise of "context engineering"* (`https://blog.langchain.com/the-rise-of-context-engineering/`)
