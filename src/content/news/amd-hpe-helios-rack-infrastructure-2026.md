---
title: AMD 與 HPE 擴大合作，公布 Helios 機櫃配套
description: HPE 公布已驗證的 Helios 網路配置和液冷參考設計；儲存、網路維運功能與另一款 Helion 機櫃分批在 2027 年推出。
whatHappened: AMD 與 HPE 12 月 2 日公布 Helios 機櫃的網路、儲存及液冷合作，以及 2027 年的產品時程。
whyItMatters: 訓練和推論採購擴大到整座機櫃後，交換器、供電冷卻與維運支援都影響部署能否落地。
whatNext: 留意 2027 年第一季的儲存與網路功能，以及第二季的 Helion 機櫃；確認客戶是否實際投產。
category: 半導體與硬體
publishDate: 2026-12-03T10:47:22+08:00
draft: false
featured: false
tags: [AMD, HPE, AI 算力, 液冷, 資料中心]
series: AI 算力結構轉折
seriesOrder: 6
sources:
  - title: AMD 公布擴大與 HPE 的合作
    url: https://newsroom.amd.com/news/amd-hpe-accelerate-ai-deployment-enterprise-modernization/
    publisher: AMD
    publishedAt: "2026-12-02"
  - title: HPE 公布機櫃配置與供應時程
    url: https://www.hpe.com/us/en/newsroom/press-release/2026/12/hpe-and-amd-accelerate-open-at-scale-ai-infrastructure-solutions.html
    publisher: HPE
    publishedAt: "2026-12-02"
  - title: AMD 與 HPE 首次公布 Helios 合作
    url: https://newsroom.amd.com/news/amd-and-hpe-expand-collaboration-to-advance-open-r/
    publisher: AMD
    publishedAt: "2025-12-02"
---

**結論先說：AMD 與 HPE 在 12 月 2 日公布 Helios 機櫃的網路配置及液冷參考設計，部分儲存與維運功能要到 2027 年才推出。** 兩家公司一年前就宣布 Helios 合作。這次給採購方更多可核對的配置和日期，公告沒有列出客戶已投產的機櫃數量。

## HPE 先公布網路與液冷設計，其他配套分批推出

HPE 已提供帶 QFX5252 交換器托盤的 Helios 驗證設計，也公布與施耐德電機合作的液冷參考設計，分 ANSI 與 IEC 版本。網路配置區分機櫃內的擴充與連往前端、儲存的對外網路。資料中心可以據此盤點現有機房的電力和冷卻條件，再確認哪些零組件及服務能隨整套系統交付。

HPE 列出的時程是，Alletra Storage MP X10000 的新增功能及 Helios 的網路維運功能預計在 2027 年第一季推出；四款第六代 EPYC 的 ProLiant Gen13 伺服器則預計在 2027 年上半年開始出貨。這些進度要分開看，不能只用「設計已可取得」推定所有配套都已交付。

## HPE 用兩種機櫃分開跑模型和代理程式

Helios 面向訓練與較重的推論。名稱相近的 Helion 在 HPE 公告裡是另一套產品，其中一個配置是液冷 CPU 機櫃，承接代理程式執行和請求路由，模型工作可留給 GPU 機櫃。HPE 預計 2027 年第二季推出 Helion。

下一個觀察點是客戶是否真的把兩類工作分開部署，以及交付後誰負責網路、液冷和例行維護。兩家公司的公告能證明產品方向和預定時程，尚不能用來估算正式工作負載的成本或推論效能。

同系列前一篇：[輝達與四家業者將在以色列分批部署逾 20 萬顆 GPU](/news/nvidia-israel-ai-datacenter-buildout-2026/)。
