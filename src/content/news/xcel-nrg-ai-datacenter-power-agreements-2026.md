---
title: "Xcel 與 NRG 簽署 AI 資料中心長期供電合約"
description: "Xcel 公布 20 年供電合約，預計新增約 4.4 GW 發電資源；NRG 則簽署 1 GW 資料中心負載的購電合約，計畫建置 1.2 GW 天然氣電廠。"
whatHappened: "兩家美國電力業者於 12 月 30 日至 31 日公布不同的 AI 資料中心長期供電案，分別估計新增資本投資 80 億美元和 32 億美元。"
whyItMatters: "資料中心擴建需要可取得的發電資源與成本分攤安排。兩項合約包含多年期供電，但發電建設與監管核准仍需時間。"
whatNext: "追蹤 Xcel 2027 年送件與監管批准、NRG 2029 至 2030 年的預計商轉節點，以及供電和實際 IT 算力啟用進度。"
category: 科技與商業
publishDate: 2027-01-01T10:23:43+08:00
draft: false
featured: false
tags: [AI 算力, 資料中心, 能源政策, Xcel Energy, NRG Energy, 美國]
sources:
  - title: "Xcel Energy Form 8-K，Item 7.01"
    url: https://www.sec.gov/Archives/edgar/data/72903/000007290326000195/xel-20261230.htm
    publisher: 美國 SEC（Xcel Energy 申報）
    publishedAt: 2026-12-31
  - title: "NRG Energy Form 8-K，Item 8.01"
    url: https://www.sec.gov/Archives/edgar/data/1013871/000110465926141492/tm2632852d1_8k.htm
    publisher: 美國 SEC（NRG Energy 申報）
    publishedAt: 2026-12-30
  - title: "NRG 天然氣發電與購電合約公告"
    url: https://www.sec.gov/Archives/edgar/data/1013871/000110465926141492/tm2632852d1_ex99-1.htm
    publisher: NRG Energy（SEC 公開附件）
    publishedAt: 2026-12-30
  - title: "Xcel 公布資料中心供電合約"
    url: https://www.reuters.com/markets/commodities/xcel-energy-signs-ai-data-center-power-deal-with-hyperscaler-invest-8-billion-2026-12-31/
    publisher: Reuters
    publishedAt: 2026-12-31
---

**結論先說：Xcel Energy 與 NRG Energy 分別簽署長期的資料中心供電協議，並規劃新增發電資源。** 兩份申報顯示，大型 AI 資料中心專案除了採購 GPU，還有長期供電、電力建設及費用分攤的工作。所公布的容量與投資金額是規劃，現階段不能列為已商轉或客戶可使用的算力。

## Xcel 將 4.4 GW 新增發電資源納入 20 年合約

Xcel 12 月 31 日公開的 Form 8-K（事件報告日期為 12 月 30 日）表示，公司在 12 月已與一家大型雲端業者達成 20 年供電協議。預計搭配約 4,400 MW 的新發電資源，其中 3,000 MW 為公司自有發電資源，1,400 MW 透過購電合約取得。公司估計需增加約 80 億美元的資本投資。

申報指出，資料中心客戶須在合約期間承擔新增用電負載相關的增額供電成本，並設有相應的信用保障，仍需符合適用的監管要求。Xcel 預期 2027 年送交監管審查。此次未揭露客戶名稱、具體場址、發電能源種類及通電日期；4.4 GW 是支援合約的新發電資源總量，未明示等同單一資料中心的 IT 負載。

## NRG 規劃在德州新建與資料中心相鄰的天然氣電廠

NRG 在 12 月 29 日簽訂購電合約，隔日發布公告。這是其 Bring Your Own Power 計畫的一部分，預計自行興建及營運總容量 1.2 GW 的天然氣複循環電廠。其中約 1 GW 對應資料中心需求，剩餘 200 MW 可支援 ERCOT 電網。該合約支撐商轉後 15 年的預期收益，專案投資額估計約 32 億美元。

NRG 預計 2029 年底啟用首部機組、2030 年初到達合約所需完整容量，時間仍取決於各項建設條件。另外 2.4 GW 的潛在計畫尚在商談，不能算入已簽署的容量。公司沒有公開這份合約的客戶身分。

## 簽署電力合約和取得可用算力之間仍有建設間隔

兩個案例呈現不同的供電機制。Xcel 經由自有發電及外部購電安排新增資源，NRG 則擬建專用鄰近電廠。對產業鏈而言，若新電源、電網連接或許可未如期完成，GPU、伺服器及機房設備即使到位，也不一定能立即投入營運。

接下來應追蹤監管批准、資本支出、設備交付及實際通電時間，而非將新增發電容量直接換算成 GPU 數量。也可參考[以色列 AI 資料中心的分批部署](/news/nvidia-israel-ai-datacenter-buildout-2026/)，分別記錄簽約容量與實際啟用的進度。
