# 11. 品質把關：如何測試、除錯與評估上下文品質

> **一句話摘要**：AI 回答出錯時，不要急著責怪模型不夠聰明——十次裡面有八次，只要把實際送進去的 Context 印出來看，就會發現是資料漏掉或塞太亂。

## 1. 除錯黃金法則：檢查「實際送出的 Context」
很多新手在調整 AI 系統時只看最後的回覆，卻沒看「系統到底塞了什麼給 AI」。建立**可觀測性（Observability / Tracing）**，記錄每一次呼叫時完整組裝好的 Context，是最有效的除錯手段。

## 2. 常見失敗原因診斷清單
當輸出不如預期時，可以依序檢查這四個檢查點：
1. **資料缺失（Missing Context）**：回答所需的關鍵事實根本沒被 RAG 撈出來，或被錯誤過濾掉了。
2. **雜訊過多（Noisy Context）**：撈出太多不相關的舊文件，或把關鍵規則埋在長文正中間導致 [[07_Context_Rot_and_Lost_in_Middle]]。
3. **指令衝突（Conflicting Instructions）**：系統指令要求「極簡回覆」，但使用者提示或範例卻給了落落長的文章，讓模型無所適從。
4. **格式與邊界模糊**：參考資料裡的文字被模型誤當成新指令執行。

## 3. 把檢查節點往前移（Shift-Left Verification）
在自動化工作流（Workflow / Loop）中，與其等最後產出成品（例如完整的 HTML 網頁）才檢查內容對不對，不如**把檢查往前移到中間節點**：
* 在大綱階段檢查「難度是否適合新手」。
* 在草稿階段檢查「是否 100% 對應 Wiki 來源、有無幻覺」。
這樣能大幅降低修改成本，也是高品質 Agent 系統的核心設計思維。

## 相關條目
* 上一篇：[[10_Structuring_and_Formatting]]
* 下一篇：[[12_Use_Cases]]
* 常見災難：[[07_Context_Rot_and_Lost_in_Middle]]

## 參考來源 (Ingested Sources)
* LangChain Blog: *Context Engineering for Agents* (`https://www.langchain.com/blog/context-engineering-for-agents`)
* LLM Agent 評估與 Tracing 工程實務整理
