---
title: "Google Antigravity 推出手機 App，可在手機上監看與核准 AI 代理"
description: "Google 12 月 21 日推出 Antigravity 的 Android 與 iOS 原生 App，可以用雲端 Remote Agents 執行任務，或遠端操控電腦上的 Antigravity。官方寫明 EEA、英國與瑞士以外的支援地區可用，Gemini Enterprise 帳號不適用。"
whatHappened: "Google 推出 Antigravity 手機 App，讓開發者在 Android、iPhone 與 iPad 上啟動、追蹤並核准 AI 代理的工作，也能遠端操控家裡或公司電腦上的 Antigravity。"
whyItMatters: "AI 寫程式的工作正從「坐在電腦前看代理寫」，變成「交代任務後離開，等需要決定時再處理」。手機 App 讓核准與審查也能移到通勤或會議空檔進行。"
whatNext: "觀察 Workspace 帳號在 iOS 上的實際支援時程、Remote Agents 的用量與收費規則，以及企業如何管理在手機上核准程式碼變更的權限。"
category: "產品與生態"
publishDate: 2026-12-23T09:06:11+08:00
draft: false
featured: false
tags: [Google, Antigravity, AI 代理, AI 程式開發, Android, iOS]
sources:
  - title: "Introducing Google Antigravity on Android and iOS"
    url: "https://antigravity.google/blog/antigravity-mobile/"
    publisher: "Google Antigravity"
    publishedAt: 2026-12-21
  - title: "Get started with Antigravity Mobile"
    url: "https://antigravity.google/docs/mobile/getting-started/"
    publisher: "Google Antigravity"
    publishedAt: 2026-12-21
  - title: "Google releases Antigravity app on Android and iPhone"
    url: "https://9to5google.com/2026/12/21/google-antigravity-android-iphone/"
    publisher: "9to5Google"
    publishedAt: 2026-12-21
  - title: "Google rolls out Antigravity mobile app for Android and iOS"
    url: "https://www.androidauthority.com/google-antigravity-mobile-app-3748845/"
    publisher: "Android Authority"
    publishedAt: 2026-12-21
---

**結論先說：Google 推出 Antigravity 手機 App，重點不是在手機上寫程式，而是讓開發者離開電腦後，仍然能追蹤 AI 代理的進度，並在需要時核准或否決它的動作。台灣不在官方排除的地區內，但帳號類型和系統版本都有門檻。**

## 兩種用法：交給雲端，或遙控自己的電腦

根據 [Google Antigravity 官方公告](https://antigravity.google/blog/antigravity-mobile/)，Antigravity 手機 App 在 12 月 21 日推出，支援 Android 與 iOS。官方把它定位成管理 AI 代理的「任務控制中心」，主要有兩種用法：

- Remote Agents：把任務交給 Google 管理的隔離雲端環境執行，電腦關機也能繼續，並可在 App 內預覽應用程式和瀏覽器畫面，也能連結 GitHub 儲存庫。
- Remote Control：比較吃資源的工作仍在自己的電腦上跑，再用手機透過加密連線，操控 macOS、Windows 或 Linux 上的 Antigravity 桌面版或 CLI。

App 首頁會把任務分成需要回應、執行中與已完成三種狀態。只有在代理卡住等待決定，或任務完成時，才會推播通知。使用者可以在手機上回答代理的提問、追加指示、查看逐行程式碼差異和測試結果，並核准或拒絕終端機指令。[9to5Google](https://9to5google.com/2026/12/21/google-antigravity-android-iphone/) 報導，Google 在上個週末已經把 Remote Agents 開放給所有人，免費用戶也能建立雲端遠端專案。

## 地區與帳號都有限制，媒體報導與官方文件說法不一

官方公告寫明，App 在 Antigravity 有支援、而且不屬於歐洲經濟區（EEA）、英國與瑞士的地區提供。可登入的帳號包括個人 Google 帳號，以及符合資格的 Google Workspace 帳號（Gemini Team 方案與 Workspace 隨用隨付），Gemini Enterprise 帳號則不適用。

[官方安裝說明](https://antigravity.google/docs/mobile/getting-started/)列出的系統需求是 Android 14 以上，或 iOS 26／iPadOS 26 以上。說明頁也寫到，Workspace 帳號必須由管理員啟用，而且在 Remote Agents 中不能連結 GitHub，只有個人帳號可以。若要遙控電腦，桌面版、Googlebook 或 CLI 需要用同一個 Google 帳號登入，並且更新到指定版本以上。

iPhone 的支援範圍，媒體報導和官方文件有出入。官方說明頁寫的是 iOS 與 iPadOS 都支援 Workspace 帳號，但 9to5Google 報導 iOS 的 Workspace 支援「即將推出」。[Android Authority](https://www.androidauthority.com/google-antigravity-mobile-app-3748845/) 則報導，iPhone 目前只能用個人帳號登入，要用 Remote Agents 還需要 Google AI Pro 或 Ultra 方案。官方公告沒有寫出 Remote Agents 的價格或用量上限，實際資格請以官方公告和 App 內顯示為準。

## 作者觀點：核准變方便，權限管理更要做好

以下是本站推論。對開發者來說，最大的改變是「等代理完成」的時間不必綁在電腦前，可以先交代任務，有需要再用手機回應。但能在手機上一鍵核准終端機指令或推送前的檢查，也代表審查容易變得太快。在小螢幕上看程式碼差異，本來就比較難看清楚。團隊如果要導入，最好先規定哪些動作只能在桌機審查、保護好要推送的分支，並確認手機遺失時能撤銷已配對電腦的權限。
