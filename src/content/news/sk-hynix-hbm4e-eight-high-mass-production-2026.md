---
title: "SK 海力士開始量產 8 層 32GB HBM4E"
description: "SK 海力士 12 月 27 日宣布 8 層 HBM4E 量產，比 6 月送樣的 12 層產品容量小；客戶驗證及大規模交貨時程仍待確認。"
whatHappened: "SK 海力士宣布完成 HBM4E 開發並啟動量產，首批為 8 層、單堆疊 32GB 的版本。"
whyItMatters: "AI 加速器的記憶體規格開始依系統效率與工作負載分化，並非每一種系統都追求最高單堆疊容量。"
whatNext: "追蹤 8 層與 12 層的客戶驗證、實際出貨與硬體平台採用規格，區分量產啟動與客戶端部署。"
category: 半導體與硬體
publishDate: 2026-12-28T10:51:10+08:00
draft: false
featured: false
tags: [SK hynix, HBM, AI 伺服器, 半導體, 記憶體]
series: AI 算力結構轉折
seriesOrder: 7
sources:
  - title: "SK hynix Completes Development and Begins Mass Production of HBM4E"
    url: https://news.skhynix.com/en/mass-production-hbm4e/
    publisher: SK hynix
    publishedAt: 2026-12-27
  - title: "SK hynix Ships Samples of 12-Layer Next-Gen HBM4E"
    url: https://news.skhynix.com/en/sk-hynix-ships-samples-of-12-layer-next-gen-hbm4e-2/
    publisher: SK hynix
    publishedAt: 2026-06-18
  - title: "中央社：SK 海力士開始生產 HBM4E"
    url: https://www.cna.com.tw/news/afe/202612270025.aspx
    publisher: 中央社
    publishedAt: 2026-12-27
---

**結論先說：SK 海力士在 12 月 27 日宣布開始量產 8 層、32GB 的 HBM4E，而 12 層的 48GB 版本在今年 6 月已提供樣品。** 這次量產的產品組合顯示客戶需求不只有最大記憶體容量，也重視供應規模與系統適用性。公告尚未公布大規模交貨日期。

## 8 層版本先量產，對應不同的容量需求

HBM 以垂直堆疊 DRAM 裸晶的方式提供高頻寬記憶體。這次產品使用八顆 32Gb 的 DRAM 裸晶，合計 256Gb（32GB）；12 層版本則是 48GB。這些數字指單一堆疊，並非整張 GPU 或一台伺服器的記憶體總量。

SK 海力士在公告中表示，AI 演算法與系統架構效率改善，使部分客戶更偏好 8 層版本，公司因此提早量產。這是廠商對需求的判讀，不能據此推斷所有 AI 工作負載都減少記憶體用量，或 12 層產品將被淘汰。

## 頻寬與功耗表現仍需看整個加速器設計

公司公布的 8 層 HBM4E 規格為：

- 每個接腳的資料傳輸速率超過 16Gbps。
- 相較上一代 HBM4，功耗效率改善超過 20%（廠商數據）。
- 採用第六代 10 奈米級（1c）DRAM 製程、12 奈米基底裸晶與 Advanced MR-MUF 封裝技術。

接腳速率與整體記憶體頻寬並不相同，後者還受介面寬度等條件影響。同樣地，元件功耗效率的改善也不能直接換算成整張加速器或資料中心的省電幅度。

## 量產時間提前，仍要等客戶完成系統驗證

SK 海力士說明，提前生產有利於提供量產規格的元件供全球客戶驗證，並依各自的系統上市時程安排供應。公司規劃同時擴充 8 層及 12 層標準產品，也與客戶合作開發客製 HBM。

後續觀察重點是客戶驗證何時完成、哪一種加速器實際採用 8 層或 12 層產品，以及公司是否公布出貨規模。公告沒有揭露個別客戶採購數量、量產良率或正式交貨日；目前不能把量產啟動等同於所有產能已轉成出貨。

延伸閱讀：[先進封裝產能與 AI 算力擴張](/news/advanced-packaging-cowos-supply-2026/)。
