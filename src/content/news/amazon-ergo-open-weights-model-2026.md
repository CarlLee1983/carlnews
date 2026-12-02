---
title: "亞馬遜推出首款自研開放權重模型 Ergo，主打便宜快速的程式代理，但頂尖能力仍落後最新封閉模型"
description: "亞馬遜 12 月 1 日在 re:Invent 發表 1.1 兆參數的開放權重模型 Ergo，權重可在 Hugging Face 下載，Bedrock 定價每百萬輸入 token 1 美元；授權免費，但年營收逾 2,000 萬美元的模型服務商須另簽協議。"
whatHappened: "亞馬遜前沿模型研究團隊 12 月 1 日發表 Ergo，這是混合專家架構、總參數 1.1 兆、每個 token 啟用 550 億參數的純文字模型，支援 100 萬 token 上下文；權重以 Amazon Ergo Open-Weights License 在 Hugging Face 公開，同時上架 Amazon Bedrock 與自家程式工具 Kiro。"
whyItMatters: "這是亞馬遜在 Nova 系列停滯一年、AGI 實驗室關閉後重新回到基礎模型競賽，也讓美國陣營多了一個能與中國 Kimi、GLM 等開放權重模型比較的選項；對企業來說，可以自架、可微調又便宜的程式代理模型，會直接影響導入 AI 的成本與資料留存方式。"
whatNext: "可觀察第三方評測是否支持亞馬遜自報的分數、Turbo 模式的正式定價、其他雲端與推論服務商是否和亞馬遜簽約上架，以及亞馬遜所說的後續 Ergo 版本何時推出。"
category: "AI 與模型"
publishDate: 2026-12-02T09:01:51+08:00
draft: false
featured: false
tags:
  - Amazon
  - Ergo
  - 開放權重模型
  - AI 代理
  - AWS re:Invent
sources:
  - title: "Introducing Amazon Ergo: A fast, cost-effective open-weights model"
    url: "https://www.aboutamazon.com/amazon-ergo"
    publisher: "About Amazon"
    publishedAt: "2026-12-01"
  - title: "Amazon-FMR/Ergo 模型卡"
    url: "https://huggingface.co/Amazon-FMR/Ergo"
    publisher: "Hugging Face"
    publishedAt: "2026-12-01"
  - title: "AWS re:Invent 2026: AI innovations, AWS news and launches"
    url: "https://www.aboutamazon.com/news/aws/aws-re-invent-2026-ai-news-updates"
    publisher: "About Amazon"
    publishedAt: "2026-12-01"
  - title: "Amazon is back in the LLM race with open-weights Ergo"
    url: "https://www.theregister.com/ai-and-ml/2026/12/02/amazon-is-back-in-the-llm-race-with-open-weights-ergo/5313855"
    publisher: "The Register"
    publishedAt: "2026-12-02"
  - title: "Amazon pitches open-weight model Ergo against China's top AI, but restricts resellers above $20 million"
    url: "https://the-decoder.com/amazon-pitches-open-weight-model-ergo-against-chinas-top-ai-but-restricts-resellers-above-20-million/"
    publisher: "The Decoder"
    publishedAt: "2026-12-01"
---

**結論先說：亞馬遜 12 月 1 日發表首款自研開放權重模型 Ergo，總參數 1.1 兆，權重可直接下載、免費商用，主打比同級模型更快更便宜的程式與代理任務。** 但從亞馬遜自己公布的數字看，Ergo 在多數公開評測仍落後中國的 Kimi K3.1 Pro，也明顯不及 Opus 5.5、GPT-6 Astra 等最新封閉模型；它的賣點是性價比與可自架，而不是能力第一。

## Ergo 是可下載的大型模型，Bedrock 每百萬輸出 token 3 美元

依亞馬遜官方介紹與 Hugging Face 模型卡，Ergo 的主要規格如下：

- 架構：混合專家（MoE）Transformer，總參數 1.1 兆，每個 token 只啟用 550 億參數。
- 上下文 100 萬 token，單次最多輸出 12.8 萬 token；只能處理文字，這一版不能讀圖片或截圖。
- 權重：MXFP4 版本約 626 GB，MXFP8 約 1.17 TB，BF16 約 2.22 TB；知識截止時間為 2026 年 6 月。
- 部署：可用 SGLang、vLLM 自架，也可在 SageMaker AI 微調，或直接走 Amazon Bedrock。

Bedrock 定價為每百萬輸入 token 1 美元、快取輸入 0.03 美元、輸出 3 美元，跑在 AWS Trainium3 上，亞馬遜稱輸出速度每秒超過 400 個 token。搭配新晶片 Trainium3SR 的 Turbo 模式可達每秒 2,200 個 token，目前只開放有限預覽，價格尚未公布。亞馬遜也說 Ergo 可接 Claude Code、Codex、OpenCode 與自家 Kiro 等程式工具。

## 授權免費，但大型模型服務商要先和亞馬遜簽約

亞馬遜官方頁面說，Ergo 採用 Amazon Ergo Open-Weights License，免授權費，可以執行、微調、修改、再散布並放進商業產品，只要遵守可接受使用政策。

《The Register》與《The Decoder》引述授權條款指出，條款另有一項限制：提供「模型即服務」（透過 API 或託管讓第三方使用模型）的業者，若本身連同關係企業在任何連續 12 個月的總營收超過 2,000 萬美元，必須先與亞馬遜另簽書面協議，才能上架 Ergo 或其修改版；其他商業用途不受這個營收門檻限制。《The Register》也報導，條款禁止嘗試反推或重建 Ergo 的訓練資料。

以下是作者推論：這項條款對一般企業自架幾乎沒有影響，真正受限的是其他雲端與大型推論平台。亞馬遜等於把權重開放給客戶，但保留了「誰能拿 Ergo 做生意跟 AWS 競爭」的談判權，這和完全無條件的開源授權不同。

## 能力在開放權重模型中名列前茅，但不是第一

亞馬遜公布的評測表中，未標註的分數是亞馬遜自己跑的，部分則來自獨立公開排行榜。幾個重點：

- 公開程式評測 DeepSWE：Ergo 74.2，Kimi K3.1 Pro 77.9，Opus 5.5 71.3，GPT-6 Astra 71.2。
- Terminal-Bench 4.0：Ergo 46.2，Kimi K3.1 Pro 63.3，Opus 5.5 65.2。
- 亞馬遜內部的 FMR-Bench AI SWE：Ergo 65.4，高於 Kimi K3.1 Pro 的 58.6，但低於 Opus 5.5 的 85.3 與 GPT-6 Astra 的 80.8。

亞馬遜說 Ergo 在 7 項程式評測中都是美國開放權重模型第一，在所有比較的開放權重模型中排第一或第二；完成同一批工程任務的平均時間 14.3 分鐘、成本 1.41 美元，比 Kimi K3.1 Pro 快 50%、便宜約 10%。《The Register》則引述第三方 Artificial Analysis 的智慧指數，Ergo 為 38 分，Kimi K3.1 Pro 為 47 分。AWS 資深副總裁 DeSantis 在主題演講中也承認，Ergo「還不如最新一代」封閉模型，但已接近。

以下是作者推論：對台灣想導入 AI 程式代理、又顧慮資料外流的企業與開發團隊，Ergo 多了一個能在自有機房或指定雲端執行的美國模型選項；但 626 GB 起跳的權重代表自架門檻不低，多數團隊實際上仍會走 Bedrock。挑模型時，與其看亞馬遜自報的排名，不如用自己的程式碼庫跑一輪測試，再比較每個任務的成本與完成率。
