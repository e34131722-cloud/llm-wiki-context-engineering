# 01. 核心概念與定義：什麼是 Context Engineering？

> **一句話摘要**：Context Engineering（上下文工程）是設計一套動態系統，在正確的時間點，把「最精準、最精簡、格式最清晰」的背景資訊放進 AI 的輸入視窗中，讓 AI 能穩定完成複雜任務。

## 1. 什麼是 Context（上下文）？
大型語言模型（LLM）本身就像一個「**智商很高、但沒有跨對話長期記憶的大腦**」。每一次我們呼叫模型時，所有送進模型輸入視窗（Context Window）的文字、圖片、對話紀錄、參考文件與工具說明的總和，就稱為 **Context（上下文）**。

模型在回答問題的當下，**只能看見這個視窗裡面的東西**；視窗外面沒有提供的公司規定、最新新聞或個人偏好，AI 一概不知道。

## 2. 生活化比喻：聰明的實習生與辦公桌
如果把 AI 想像成一位剛報到的聰明實習生：
* **沒有 Context Engineering**：你只丟給他一句話「幫我回覆這個客戶」，但他桌上空空如也，不知道公司報價、不知道客戶過去買過什麼，最後只好自己亂猜（產生幻覺）。
* **做好 Context Engineering**：你在他動筆前，幫他把整張辦公桌準備妥當——放好最新產品手冊、這名客戶過去三個月的往來信件摘要，以及查詢庫存的電腦權限。他自然就能寫出精準專業的回覆。

## 3. 為什麼這門技術在近年成為顯學？
隨著 AI 應用從「一問一答的聊天機器人」演進為「能自主規劃、呼叫工具、跨多步驟執行的 AI Agent（代理人）」，單靠人類手動修改一句提示詞已經無法應付複雜環境。系統必須學會**自動化管理有限的注意力資源（Context Window）**，這正是 Context Engineering 誕生的背景。

## 相關條目
* 下一篇：[[02_Prompt_vs_Context]]
* 深入元件：[[03_System_Instructions]]、[[04_Memory_Architecture]]

## 參考來源 (Ingested Sources)
* Anthropic Engineering: *Effective context engineering for AI agents* (`https://www.anthropic.com/research/effective-context-engineering-for-ai-agents`)
* Andrej Karpathy (2025): 關於 Context Engineering 作為「將正確資訊填滿上下文視窗的精細藝術與科學」之論述
