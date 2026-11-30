# 03. 元件一：系統指令（System Instructions）與「適中高度」原則

> **一句話摘要**：系統指令是 AI 的「員工守則」，決定了它的角色、邊界與行事風格。寫得太死板會失去彈性，寫得太模糊又會失控。

## 1. 什麼是 System Instructions？
在每一次對話開始時，系統會偷偷在最前面加上一段使用者看不見的設定，這就是系統指令（System Prompt / Instructions）。它通常包含：
* **角色與目標**：你是誰？你的任務是什麼？（例如：親切的課程助教）
* **行為邊界與護欄**：哪些事情絕對不能做？（例如：不可編造 Wiki 以外的事實）
* **輸出格式規範**：要用表格、條列還是特定 JSON 格式回覆？

## 2. Anthropic 提出的「適中高度（Goldilocks Zone）」原則
新手寫系統指令最常落入兩個極端：
1. **高度太低（過度硬編碼 / Brittle）**：把指令寫成密密麻麻的 `if-else` 條文（例如「如果使用者說 A 就回 B，如果說 C 且時間在下午就回 D」）。這樣不只浪費大量 Token，只要遇到沒預料到的狀況，系統就會立刻崩潰。
2. **高度太高（過於籠統 / Vague）**：只寫一句「請你當一個很棒且有用的助手」。模型缺乏具體指引，每次回答的品質與風格會飄忽不定。

**最佳實踐（Goldilocks Zone）**：用清晰、直接的原則描述「期望的行為邏輯與判斷標準」，搭配 1～2 個高品質的範例（Few-shot examples），讓模型既懂規則又保有推理彈性。

## 3. 系統指令的結構化建議
建議使用清楚的區塊標題（如 Markdown `##` 或 XML 標籤）將系統指令分段：
* `<role>`：角色定位
* `<rules>`：核心規則（條列 3～5 條最重要原則即可）
* `<output_format>`：期望的輸出範例

## 相關條目
* 上一篇：[[02_Prompt_vs_Context]]
* 下一篇：[[04_Memory_Architecture]]
* 排版技巧：[[10_Structuring_and_Formatting]]

## 參考來源 (Ingested Sources)
* Anthropic Engineering: *Effective context engineering for AI agents* (`https://www.anthropic.com/research/effective-context-engineering-for-ai-agents`)
