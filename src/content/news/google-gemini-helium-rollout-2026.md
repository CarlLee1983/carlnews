---
title: "Google 推出 Gemini Helium，主打更快更省的代理工作"
description: "Google 12 月 18 日發表 Gemini Helium，API 定價每百萬輸入 token 1.5 美元、輸出 7.5 美元，並開始在 Gemini 應用程式、API 與 Workspace 陸續推出。效能數字多為 Google 自評，Workspace 功能需分批開放。"
whatHappened: "Google 發表以 Gemini 4 Hydrogen 為基礎調整的 Gemini Helium，定位為高頻率、低延遲的工作模型，並設為新版 Gemini 代理的預設模型。"
whyItMatters: "距 Hydrogen 推出僅約五週，Google 就把重點轉向成本與速度，顯示大量子代理與工具呼叫的情境，正成為模型競爭的主戰場。"
whatNext: "觀察第三方獨立評測是否重現 Google 的數字、Workspace 功能在台灣帳戶的實際開放時間，以及開發者從舊 Flash 模型轉移的情況。"
category: "AI 與模型"
publishDate: 2026-12-19T09:07:00+08:00
draft: false
featured: false
tags: [Google, Gemini, Gemini Helium, AI 模型, Google Workspace, AI 代理]
sources:
  - title: "Introducing Gemini Helium"
    url: "https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/"
    publisher: "Google"
    publishedAt: 2026-12-18
  - title: "Introducing Gemini Helium in Google Workspace"
    url: "https://workspaceupdates.googleblog.com/2026/12/introducing-gemini-helium-in-google-workspace.html"
    publisher: "Google Workspace Updates"
    publishedAt: 2026-12-18
  - title: "Gemini Helium model card"
    url: "https://deepmind.google/models/model-cards/gemini-helium/"
    publisher: "Google DeepMind"
    publishedAt: 2026-12-18
  - title: "Google新模型Gemini Helium登場！接棒上月才推出的Hydrogen，寫程式最快達2倍速"
    url: "https://ai.ltn.com.tw/article/breakingnews/5677483"
    publisher: "自由時報"
    publishedAt: 2026-12-18
  - title: "Google introduces Gemini Helium"
    url: "https://www.androidauthority.com/google-introduces-gemini-helium-3748410/"
    publisher: "Android Authority"
    publishedAt: 2026-12-18
---

**結論先說：Google 在 12 月 18 日發表 Gemini Helium，重點不是做出最大的模型，而是把接近前代旗艦的能力，用更低的成本和延遲提供給大量自動化工作。**不過，多數效能數字來自 Google 自己的測試。Workspace 功能也要分批開放，台灣使用者看到的時間可能會晚於公告日。

## Helium 的定位是高頻工作，不是取代最大模型

根據 [Google 官方部落格](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/)，Helium 主要用在大量工作負載、平行子代理與日常的複雜任務，適合那些交給更大模型會太慢或太貴的高頻工具呼叫。[模型卡](https://deepmind.google/models/model-cards/gemini-helium/)說明，Helium 是以 Gemini 4 Hydrogen 為基礎調整而成。[自由時報](https://ai.ltn.com.tw/article/breakingnews/5677483)指出，Hydrogen 在 11 月 12 日才推出。本站先前報導 [Gemini Tasks 免費擴至六國](/news/gemini-tasks-free-six-countries-2026/)時，背景任務使用的也是 Hydrogen。

API 定價為每百萬輸入 token 1.5 美元、每百萬輸出 token 7.5 美元，上下文視窗為 100 萬 token。自由時報報導，這個價格維持前代水準。Google 也在 API 重新提供 minimal 最低推理等級，方便開發者把對延遲敏感的路由與大量工作，從舊 Flash 模型轉到 Helium。

## 效能改善來自 Google 自評，要分開看

Google 列出的幾項比較，都是 Helium 與 Hydrogen 在不同測試上的成績，彼此不能合併成單一排名：

- Artificial Analysis Intelligence Index v5.1：在 xhigh 推理設定下，Helium 得 55 分，Hydrogen 為 50 分。
- Arena 的 Code Arena WebDev 排行榜：Helium 1,755 分，Hydrogen 1,699 分。
- Arena 的 Agent Arena Index：Google 表示，Helium 完成任務的中位時間少 43%，每項任務的中位成本低 17%。
- Gray Swan 間接提示注入測試 2.0：攻擊成功率為 1.3%，Hydrogen 為 3.7%。

Google 也表示，在預設推理設定下，Helium 就能達到 Hydrogen 的最高智慧分數，輸出 token 卻少 40% 以上。在內部程式開發測試中，medium 設定的估計成本降低 20% 到 30%，xhigh 設定的單輪程式編寫最快可快到兩倍。這些是官方公布的測試結果，實際成本仍要看各團隊的提示長度、推理等級與工具呼叫次數。

## 台灣使用者會分批看到，Workspace 需要等待

Google 表示，Helium 正在全球陸續推出，涵蓋 Gemini API、Google AI Studio、Antigravity、企業版 Gemini 與 Gemini 應用程式。免費用戶會透過自動選擇模型的機制，在適合的提問中用到 Helium。Google 搜尋的 AI 模式則先開放給 Google AI Pro 與 Ultra 訂閱用戶。Helium 也是新版 Gemini 代理的預設模型。

[Google Workspace 更新公告](https://workspaceupdates.googleblog.com/2026/12/introducing-gemini-helium-in-google-workspace.html)指出，Docs、Sheets、Slides 與 Apps Script 會陸續接上 Helium，管理員可以沿用既有的 Gemini 設定來控管。Workspace 功能從 12 月 18 日開始延伸推出，可能要超過 15 天才會出現，而且只在支援的市場與語言提供。官方公告沒有另外列出台灣時程，企業 IT 應以帳戶實際出現的功能與管理控制台為準。

## 作者觀點：模型競爭正轉向「每項任務的成本」

以下是本站推論。Hydrogen 推出約五週後，Google 就發表 Helium，而且宣傳重點放在成本、速度與子代理協作，而不是單一最高分。這代表 AI 代理普及之後，企業在意的是一個任務要呼叫模型幾十次時，總成本與等待時間能不能接受。對台灣開發團隊來說，比較實際的做法是用自己的工作流程，比較 Helium 和現有模型的成本、錯誤率與延遲，不要只看官方排行榜。
