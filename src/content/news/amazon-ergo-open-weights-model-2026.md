---
title: "亞馬遜開放 Ergo 模型權重，主打程式開發代理"
description: "亞馬遜 12 月 1 日發布開放權重模型 Ergo，聚焦程式開發與代理任務。Bedrock 每百萬輸入 token 定價 1 美元，超過授權門檻的模型代管業者須另簽協議。"
whatHappened: "亞馬遜前沿模型研究團隊 12 月 1 日發表 Ergo，這是混合專家架構、總參數 1.1 兆、每個 token 啟用 550 億參數的純文字模型，支援 100 萬 token 上下文；權重以 Amazon Ergo Open-Weights License 在 Hugging Face 公開，同時上架 Amazon Bedrock 與自家程式工具 Kiro。"
whyItMatters: "同一款程式開發模型可透過 Bedrock 使用，也可下載權重自架；但 626 GB 起跳的權重與模型代管條款，會影響企業的部署選擇。"
whatNext: "可觀察第三方評測是否支持亞馬遜自報的分數、Turbo 模式的正式定價、其他雲端與推論服務商是否和亞馬遜簽約上架，以及亞馬遜所說的後續 Ergo 版本何時推出。"
category: "AI 與模型"
publishDate: 2026-12-02T09:01:51+08:00
updatedDate: 2026-12-02T10:45:25+08:00
updateNote: "更正「首款」的說法，並依 AWS 原文補充授權範圍與評測口徑。"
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
  - title: "Amazon Ergo 產品規格及價格"
    url: "https://aws.amazon.com/products/ergo/"
    publisher: "AWS"
  - title: "Amazon Ergo Open-Weights License"
    url: "https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-amazon-ergo-1-0-license.html"
    publisher: "AWS"
    publishedAt: "2026-12-01"
  - title: "Introducing Chronos-2: From univariate to universal forecasting"
    url: "https://www.amazon.science/blog/introducing-chronos-2-from-univariate-to-universal-forecasting"
    publisher: "Amazon Science"
    publishedAt: "2025-10-20"
  - title: "Chronos-2 模型卡與權重"
    url: "https://huggingface.co/amazon/chronos-2"
    publisher: "Amazon Science"
---

**結論先說：亞馬遜 12 月 1 日推出開放權重模型 Ergo，聚焦程式開發與需要多步驟的代理任務。** 它可以從 Bedrock 使用，也可以自行下載權重部署。亞馬遜先前已在 2025 年 10 月發布時間序列預測模型 [Chronos-2](https://www.amazon.science/blog/introducing-chronos-2-from-univariate-to-universal-forecasting)，並以 [Apache 2.0 公開權重](https://huggingface.co/amazon/chronos-2)；Ergo 的新意在於用途，不是亞馬遜第一次公開模型權重。

## Ergo 是可下載的大型模型，Bedrock 每百萬輸出 token 3 美元

依亞馬遜官方介紹與 Hugging Face 模型卡，Ergo 的主要規格如下：

- 架構：混合專家（MoE）Transformer，總參數 1.1 兆，每個 token 只啟用 550 億參數。
- 上下文 100 萬 token，單次最多輸出 12.8 萬 token；只能處理文字，這一版不能讀圖片或截圖。
- 權重：MXFP4 版本約 626 GB，MXFP8 約 1.17 TB，BF16 約 2.22 TB；知識截止時間為 2026 年 6 月。
- 部署：可用 SGLang、vLLM 自架，也可在 SageMaker AI 微調，或直接走 Amazon Bedrock。

Bedrock 定價為每百萬輸入 token 1 美元、快取輸入 0.03 美元、輸出 3 美元，跑在 AWS Trainium3 上，亞馬遜稱輸出速度每秒超過 400 個 token。搭配新晶片 Trainium3SR 的 Turbo 模式可達每秒 2,200 個 token，目前只開放有限預覽，價格尚未公布。亞馬遜也說 Ergo 可接 Claude Code、Codex、OpenCode 與自家 Kiro 等程式工具。

## 自用不受營收門檻限制，模型代管業者須另看第三條

[官方授權](https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-amazon-ergo-1-0-license.html)不收授權費，允許執行、微調、修改及再散布，但使用者仍須遵守附帶條件與可接受使用政策。第三條適用於透過 API 或託管端點向第三方提供模型推論或微調的業者。業者與關係企業在任一連續 12 個月的合計總營收逾 2,000 萬美元，須在以模型即服務方式提供 Ergo 或其客製版本前，先與亞馬遜另簽書面協議。

條文排除內部使用、研究，以及不屬於模型即服務的自家產品功能。授權亦限制以 Ergo 反推或重建它的訓練資料。企業如果準備把模型直接提供給客戶控制輸入並取得輸出，應先核對第三條，不能只依「開放權重」判斷。

## Ergo 在不同評測的相對排名會變動

依 [Amazon FMR 模型卡](https://huggingface.co/Amazon-FMR/Ergo)，Ergo 在公開程式評測 DeepSWE 得 74.2%，Terminal-Bench 4.0 得 46.2%；在亞馬遜自設的 FMR-Bench AI SWE 得 65.4%。三項的基準與題目不同，不適合合成單一排名。

[AWS 產品頁](https://aws.amazon.com/products/ergo/)公布，Ergo 在亞馬遜挑選的 7 項程式評測中，對照表內的美國開放權重模型均排名第一；納入它所比較的所有開放權重模型後，則是 7 項中的 4 項第一。這些數字有明確的比較範圍，不能延伸成所有代理任務的表現。

以下是作者推論：對台灣想導入 AI 程式代理、又顧慮資料外流的企業與開發團隊，Ergo 多了一個能在自有機房或指定雲端執行的美國模型選項；但 626 GB 起跳的權重代表自架門檻不低，多數團隊實際上仍會走 Bedrock。挑模型時，與其看亞馬遜自報的排名，不如用自己的程式碼庫跑一輪測試，再比較每個任務的成本與完成率。
