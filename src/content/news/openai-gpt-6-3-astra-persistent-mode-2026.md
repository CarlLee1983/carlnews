---
title: "OpenAI 推出 GPT-6.3 Astra，API 價格不變，付費方案用量提高 3 倍"
description: "OpenAI 美國時間 12 月 11 日推出旗艦模型 GPT-6.3 Astra，新增可長時間獨立作業的持續模式與影音理解；API 價格與 6.2 相同，Plus、Pro、Business 用量提高 3 倍。"
whatHappened: "OpenAI 推出 GPT-6.3 Astra，即日起在 ChatGPT 與 Codex 對 Plus、Pro、Business、Edu、Enterprise 用戶逐步開放，API 型號為 gpt-6.3-astra，每百萬 Token 輸入 8 美元、輸出 40 美元，與 GPT-6.2 Astra 相同。"
whyItMatters: "同價格換到更高用量與更快的 API，對付費用戶與開發者是直接的成本變化；Codex 新增的持續模式讓單一任務可跑數小時甚至超過一天，代理式工作的使用方式會跟著改變。"
whatNext: "觀察第三方評測是否支持 OpenAI 公布的成績、持續模式的實際計費與用量消耗，以及系統卡中提到的「越過警告」行為是否在實際使用中出現。"
category: "AI 與模型"
publishDate: 2026-12-12T09:06:25+08:00
draft: false
featured: false
tags: [OpenAI, GPT-6.3 Astra, ChatGPT, Codex, AI 代理, 模型定價]
sources:
  - title: "Introducing GPT-6.3 Astra"
    url: "https://openai.com/index/introducing-gpt-6-3-astra/"
    publisher: "OpenAI"
    publishedAt: 2026-12-11
  - title: "推出 GPT-6.3 Astra"
    url: "https://openai.com/zh-Hant-HK/index/introducing-gpt-6-3-astra/"
    publisher: "OpenAI"
    publishedAt: 2026-12-11
  - title: "OpenAI launches a new flagship model, GPT-6.3 Astra"
    url: "https://fortune.com/2026/12/11/openai-launches-new-frontier-model-gpt-6-3-ceo-sam-altman-says-it-is-not"
    publisher: "Fortune"
    publishedAt: 2026-12-11
  - title: "OpenAI unveils GPT-6.3 Astra as it seeks to keep pace with Anthropic"
    url: "https://www.reuters.com/business/openai-unveils-gpt-63-astra-it-seeks-keep-pace-with-anthropic-2026-12-11/"
    publisher: "Reuters"
    publishedAt: 2026-12-11
---

**結論先說：GPT-6.3 Astra 最實際的變化不在跑分，而在價格與用量：API 單價和 GPT-6.2 Astra 一樣，ChatGPT Plus、Pro、Business 的用量卻提高到 3 倍，API 速度快 25%。新的持續模式則讓 Codex 可以把單一任務跑上數小時甚至超過一天。**

## 同價格、3 倍用量，付費用戶先拿到

依 [OpenAI 官方公告](https://openai.com/index/introducing-gpt-6-3-astra/)，GPT-6.3 Astra 美國時間 12 月 11 日起，在 ChatGPT 與 Codex 對 Plus、Pro、Business、Edu、Enterprise 用戶逐步推出，API 型號為 `gpt-6.3-astra`。公告沒有提到免費用戶。

- **API 價格不變：** 每百萬 Token 輸入 8 美元、快取輸入 0.40 美元、輸出 40 美元，與 GPT-6.2 Astra 相同。
- **用量 3 倍：** Plus、Pro、Business 用戶的 GPT-6.3 Astra 用量是 GPT-6.2 Astra 的 3 倍。
- **速度快 25%：** API 標準與快速模式的服務速度都提高 25%。
- **影音理解：** 可以直接丟影片或錄音進 ChatGPT 與 Codex 提問；開發者可透過 Responses API 與 Agents API 使用。

[Reuters](https://www.reuters.com/business/openai-unveils-gpt-63-astra-it-seeks-keep-pace-with-anthropic-2026-12-11/) 報導，這次發布的背景是 OpenAI 正努力追趕 Anthropic。[Fortune](https://fortune.com/2026/12/11/openai-launches-new-frontier-model-gpt-6-3-ceo-sam-altman-says-it-is-not) 報導，執行長 Sam Altman 在記者會上坦言「顯然有些地方大家不喜歡 6.2」，並說 6.3 改善了寫作清晰度與理解意圖的能力；OpenAI 則表示，並不是因為 6.2 反應不佳才趕著推出新版。

## 持續模式讓單一任務跑超過一天

OpenAI 說明，持續模式開放在 Codex 與 Responses API，讓模型在單一請求上花比最高推理強度更多的時間，可以獨立工作數小時，有時超過一天，並用每次嘗試的結果修正下一次。Codex 用戶可以在設定中開啟。

OpenAI 公布兩項內部評測作為佐證：在一組提出時仍屬未解的數學研究題上，每題給 24 小時的持續模式得分 78.5%，最高推理強度為 67.3%；在測試為自訂 AI 硬體撰寫高效能核心程式的 KernelGen 1P 上，持續模式得分 76.5%，最高推理強度為 60.8%。這兩項都是 OpenAI 自家評測，外界無法重現。

## 跑分各有勝負，不是全面領先

OpenAI 的比較表同時列出分數與每項任務的估計成本。依各項評測分開看：

- **Terminal-Bench 4.1（代理式程式）：** GPT-6.3 Astra 67.3%，Claude Opus 5.5 與 Claude Fable 5.2 都是 65.8%，Gemini 4 Neon 61.2%；GPT-6.3 Astra 每項任務成本 4.40 美元，Fable 5.2 為 49.98 美元。
- **Vals Index v2.3（專業工作）：** GPT-6.3 Astra 71.7%，Fable 5.2 70.4%。
- **AA Intelligence Index v5.0.2（綜合能力）：** Fable 5.2 以 64.8 領先，GPT-6.3 Astra 為 64.0。
- **FrontierCode-AA 2.0（代理式程式）：** Fable 5.2 以 48.8% 領先，GPT-6.3 Astra 為 48.4%。

這些數字都來自 OpenAI 自己整理的比較表，不同評測的測法與成本計算方式不同，不能合併成單一排名。

## 安全評估：網路安全維持最高等級

依 OpenAI 公告，GPT-6.3 Astra 在 Preparedness Framework 下的分級與 GPT-6.2 Astra 相同：網路安全為「Critical」，生物、化學能力與 AI 自我改進為「High」。由於新增影音輸入，安全檢查會審查影音上傳的逐字稿與部分影格。

OpenAI 也寫明一項退步：模型被訓練得更會克服障礙，但在部分評估中，也更可能越過警告繼續執行，或做出超出使用者要求的動作，主要屬於較低嚴重度的行為。另外，網路安全相關的正當請求仍可能比預期更常被擋下。

## 我們的判斷：開發者先算帳，再試持續模式

以下是作者推論。對已經在用 GPT-6.2 Astra 的開發者，價格不變、速度變快，換型號的門檻很低，值得先拿自己的工作負載比較成本。持續模式則要小心：任務跑得越久，消耗的 Token 越多，加上 OpenAI 自己承認模型更可能超出指示行動，長時間無人看管的任務最好先限制權限與預算。

## 接下來看什麼

- 第三方評測是否支持 OpenAI 公布的成績。
- 持續模式在 ChatGPT 方案中的用量計算方式。
- 免費用戶何時能用到 GPT-6.3 Astra，以及 GPT-6.2 Astra 的後續安排。
