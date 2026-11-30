# 07. 常見災難：上下文腐化（Context Rot）與大海撈針失靈

> **一句話摘要**：就算模型號稱支援一百萬字視窗，把所有資料一股腦全塞進去反而會讓 AI 變笨、漏看重點且帳單暴增。

## 1. 什麼是上下文腐化（Context Rot）？
隨著輸入視窗內的文字越來越長、塞入越來越多雜亂資訊，AI 模型提取正確資訊與進行邏輯推理的準確率會明顯下降，這種現象稱為 **Context Rot（上下文腐化）**。原因在於 Transformer 架構的注意力機制（Attention）是有限資源，每多加一個無關的字，就會稀釋模型對真正重點的注意力。

## 2. 大海撈針失靈（Lost in the Middle）
史丹佛大學等研究團隊發現，LLM 閱讀長文時的注意力呈現「**U 型曲線**」：
* **開頭（最前面）**：記憶最清晰（首因效應）。
* **結尾（最後面）**：記憶最清晰（近因效應）。
* **正中間**：注意力最低谷，極容易漏看藏在長文正中央的關鍵數字或規則。

> **實務啟示**：最重要的規則與最關鍵的參考資料，應該盡量放在 Context 的**最開頭或最結尾**，不要埋在一堆冗長紀錄的中間。

## 3. 其他兩大常見災難
* **上下文污染（Context Pollution / Distraction）**：對話歷史中殘留的錯誤嘗試、過時程式碼或無關閒聊，會誘導模型重複犯同樣的錯。
* **延遲與成本飆升**：輸入的 Token 越多，每次推論需要的運算量越大，不僅 API 費用線性甚至倍數上升，使用者等待第一個字出現的時間（TTFT）也會明顯拉長。

## 相關條目
* 上一篇：[[06_Tools_and_MCP]]
* 解法上篇：[[08_Optimization_Write_Select]]
* 解法下篇：[[09_Optimization_Compress_Isolate]]

## 參考來源 (Ingested Sources)
* iT 邦幫忙：*LLM 為什麼會漏掉細節？從 Context Window 到 Lost in the Middle* (`https://ithelp.ithome.com.tw/articles/10381185`)
* Liu et al. (2023): *Lost in the Middle: How Language Models Use Long Contexts* (arXiv:2307.03172)
