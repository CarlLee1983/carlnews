---
title: "Android 18 首個 Beta 釋出，2 月就要定案 API，Pixel 6 不在支援名單"
description: "Google 12 月 4 日釋出 Android 18 Beta 1，改為約每兩週更新一次，目標 2 月達到平台穩定、第二季推出正式版。這是年度唯一含破壞性行為變更的大版本，Pixel 6 系列不在支援機型清單上。"
whatHappened: "Google 美國時間 12 月 4 日在 Android 開發者部落格發布 Android 18（API level 38）第一個 Beta，重點包括背景服務的記憶體軟上限、所有 App 改用無鎖 MessageQueue、ART 預設啟用時間式垃圾回收，以及照片挑選器的新 API。"
whyItMatters: "Android 18 是年度主要 SDK 版本，也是唯一安排會影響 App 行為變更的版本；開發者從現在到 2 月平台穩定前只有約兩個月就要開始相容性測試，而 Pixel 6 系列使用者則看不到這次的 Beta。"
whatNext: "可觀察後續每兩週一次的 Beta 新增功能、2 月平台穩定版是否如期到來、Google Play 2027 年 2 月記憶體相關 Android Vitals 門檻，以及 Pixel 6 系列後續的安全更新安排。"
category: "產品與生態"
publishDate: 2026-12-06T09:01:02+08:00
draft: false
featured: false
tags:
  - Android 18
  - Google
  - Pixel
  - 作業系統更新
  - App 開發
sources:
  - title: "The first beta of Android 18"
    url: "https://developer.android.com/blog/posts/the-first-beta-of-android-18"
    publisher: "Android Developers' Blog"
    publishedAt: "2026-12-04"
  - title: "Get Android 18"
    url: "https://developer.android.com/about/versions/18/get"
    publisher: "Android Developers"
    publishedAt: "2026-12-04"
  - title: "Google 首度公開 Android 18 系統 明年第二季推正式版"
    url: "https://www.ettoday.net/news/20261205/3283780.htm"
    publisher: "ETtoday 新聞雲"
    publishedAt: "2026-12-05"
---

**結論先說：Android 18 的 Beta 比往年更早登場，Google 打算 2 月就定案 API、第二季推正式版；對開發者來說，相容性測試的時間窗口變短了，對 Pixel 6 系列使用者來說，這次已不在官方 Beta 支援名單上。**

## 時程提前：每兩週一版，2 月就要平台穩定

依 Google 在 [Android 開發者部落格](https://developer.android.com/blog/posts/the-first-beta-of-android-18)的說明，Android 18 Beta 1 於美國時間 12 月 4 日釋出，之後大約每兩週推送一次更新，新功能與修正通過內部驗證後就直接放進 Beta，不再等每月的大里程碑。這段期間 Android 17 QPR3 的 Beta 也同步收尾，兩條測試線並行。

Google 表示，Android 18（API level 38）是年度主要 SDK 版本，包含計畫中的 App 破壞性行為變更，也是唯一會更新 NDK 的版本。平台穩定里程碑目標在 2 月，屆時 SDK/NDK API 與面向 App 的行為大致定案；之後的季度更新中，只有第二季那一版會帶入計畫中的破壞性變更。

[ETtoday](https://www.ettoday.net/news/20261205/3283780.htm) 指出，Android 17 是在今年 2 月才釋出首個 Beta，這次 Android 18 的開發進度明顯提前。

## 開發者要注意的變更：記憶體上限與無鎖 MessageQueue

這次 Beta 1 的內容大多面向開發者，官方列出的重點如下：

- **背景服務的記憶體軟上限：** 當 App 程序只剩沒有可見畫面的服務在跑時，系統會依服務角色與裝置記憶體大小套用軟上限。超過上限不會直接終止 App，而是由核心回收冷頁面、把閒置記憶體壓縮到 zRAM。相機、麥克風與通話類服務，以及有可見畫面的程序不受限制。這項功能會在 Beta 期間逐步開放，不一定第一天就生效。
- **所有 App 改用無鎖 MessageQueue：** 舊的上鎖實作被移除，不論 targetSdkVersion 都改用無鎖版本。用反射讀取 MessageQueue 私有欄位的 App 或 SDK，相關欄位在 Android 18 會回傳 null。
- **ART 預設啟用時間式垃圾回收：** 這項機制在 Android 17 先於 Pixel 上推出，Android 18 改為預設啟用，官方說明多數 App 不需改程式。
- **ART 開始在執行期檢查 sealed 類別規則：** 動態載入 DEX、使用自訂 ClassLoader 或改寫位元組碼的 App 需要重新驗證。
- **照片挑選器新 API：** 嵌入式照片挑選器可以限制分頁、加入內嵌相機按鈕。

Google 也提醒，採用這些記憶體預算與分析工具，有助於應對 Google Play 2027 年 2 月針對記憶體用量的 Android Vitals 品質門檻。我們的判斷是，對依賴背景同步、下載或播放的 App 來說，記憶體軟上限是這次最值得及早測試的變更。

## 一般使用者：功能還在早期，Pixel 6 系列不在名單

依官方[支援機型頁](https://developer.android.com/about/versions/18/get)，可以取得 Android 18 的機型從 Pixel 7、7 Pro、7a、Pixel Tablet、Pixel Fold 一路到 Pixel 11 系列，Pixel 6、6 Pro 與 6a 不在清單上。ETtoday 報導進一步指出，Pixel 6 與 6a 將不再適用未來的新版本。

ETtoday 引述 Android Authority 的觀察報導，Beta 中可見的使用者端變化包括私人 DNS 設定獨立顯示、鎖定畫面兩側可放 App 捷徑，以及通知圓點可顯示數字；這些屬於媒體觀察，Google 官方文章沒有列出，正式版是否保留仍有變數。

## 接下來看什麼

- 每兩週一次的 Beta 更新會陸續加入哪些使用者端功能。
- 2 月平台穩定版是否如期推出，以及第二季正式版的上線時間。
- Pixel 6 系列後續的系統與安全更新安排。
