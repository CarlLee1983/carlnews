---
title: "OpenAI 與 Anthropic 證實未發布模型找到密碼學弱點，自家系統 2027 上半年前改用後量子密碼"
description: "OpenAI 與 Anthropic 12 月 5 日發表聯合聲明，證實美國政府本週警告所指的密碼學新發現，來自兩家測試未發布模型時的研究；兩家強調沒有立即威脅，但把自家後量子密碼遷移從數年後提前到 2027 年上半年。"
whatHappened: "OpenAI 與 Anthropic 美國時間 12 月 5 日發表聯合聲明，表示兩家研究人員近幾個月在測試未發布模型時，分別發現網路常用的部分密碼學存在數學上的弱點，已通報美國政府；這正是 ONCD、NSA 與 CISA 12 月 2 日聯合聲明所提到的發現。"
whyItMatters: "兩家頂尖 AI 實驗室公開證實，前沿模型的數學能力已經實際影響現行密碼學的安全評估；兩家沒有公布受影響的演算法，但把自家遷移時程大幅提前，等於向所有依賴現行加密的企業發出訊號。"
whatNext: "可觀察是否有官方點名受影響的演算法、瀏覽器與憑證機構的後續調整、NIST 與 NSA 是否更新遷移時程，以及其他 AI 實驗室是否跟進公開類似發現。"
category: "AI 與模型"
publishDate: 2026-12-07T09:01:13+08:00
draft: false
featured: false
tags:
  - OpenAI
  - Anthropic
  - 後量子密碼
  - 密碼學
  - NSA
  - 資安
sources:
  - title: "Joint statement from OpenAI and Anthropic on recent advances in cryptography"
    url: "https://openai.com/index/joint-statement-recent-advances-cryptography/"
    publisher: "OpenAI"
    publishedAt: "2026-12-05"
  - title: "Joint Statement from ONCD, NSA, and CISA on Recent Advances in Cryptographic and Cybersecurity Capabilities"
    url: "https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662453/joint-statement-from-oncd-nsa-and-cisa-on-recent-advances-in-cryptographic-and/"
    publisher: "National Security Agency"
    publishedAt: "2026-12-02"
  - title: "NSA Advises Immediate Transition to Post-Quantum Cryptography to Protect National Security Systems"
    url: "https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/"
    publisher: "National Security Agency"
    publishedAt: "2026-12-02"
  - title: "Anthropic, OpenAI confirm flaws in cryptography securing the internet"
    url: "https://www.bleepingcomputer.com/news/security/anthropic-openai-confirm-flaws-in-cryptography-securing-the-internet/"
    publisher: "BleepingComputer"
    publishedAt: "2026-12-05"
  - title: "Anthropic and OpenAI speed up plans for new security to 2027 'from several years out' while restricting access to cryptographic research"
    url: "https://fortune.com/2026/12/05/anthropic-openai-post-quantum-cryptography-security-2027-nsa-cryptographic-research/"
    publisher: "Fortune"
    publishedAt: "2026-12-05"
---

**結論先說：美國政府本週警告的「密碼學新發現」來源已經確認，就是 OpenAI 與 Anthropic 測試未發布模型時找到的弱點；兩家說目前沒有立即威脅，但把自家系統改用後量子密碼的時間從數年後提前到 2027 年上半年，這個動作本身比任何說明都更有分量。**

## 兩家證實：弱點來自未發布模型，已先通報政府

根據 [OpenAI 與 Anthropic 的聯合聲明](https://openai.com/index/joint-statement-recent-advances-cryptography/)，兩家研究人員近幾個月在測試尚未發布的模型時，分別發現保護網路的部分密碼學存在弱點。聲明指出，這些弱點「存在於底層數學，而且一直都在」，不影響 NIST 的後量子密碼標準，對大眾也不構成立即威脅。

兩家表示，發現後已立即通報美國政府，並與政府密切協商要揭露哪些內容、何時揭露；政府 12 月 2 日的公告提到的就是這些發現。聲明也特別說明，這次的弱點與 Anthropic 稍早發表的格密碼論文無關。

在資訊控管上，兩家表示已限制這些發現的存取權限、加強最強模型周邊的安全措施，不公開方法與確切發現時間，同時加強商用與內部模型的防護，避免模型被用來協助開發針對常用密碼學的新攻擊。

## 政府先發警告：AI 數學能力已影響現行加密

12 月 2 日，美國國家網路總監辦公室（ONCD）、國家安全局（NSA）與網路安全暨基礎設施安全局（CISA）發表[聯合聲明](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662453/joint-statement-from-oncd-nsa-and-cisa-on-recent-advances-in-cryptographic-and/)，指出美國公司開發的最新一代前沿模型已能解決部分數學難題，美國業者也已揭露影響現行部分密碼學安全的發現。三個機關與業者諮詢後的評估是，這些進展目前「不構成立即且廣泛的威脅」，但產業與政府必須加速升級數位基礎設施。

[NSA 同日發布的新聞稿](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/)則要求國家安全系統的擁有者、營運者與供應商立即加速轉向後量子密碼，並列出具體步驟，包括盤點密碼學依賴、優先處理韌體簽章與硬體信任根，以及在採購規格中要求 CNSA 2.0。NSA 也提醒，對手已經在蒐集加密資料，準備等能力成熟後再解密。

## 受影響的演算法仍未公開，市場傳聞要分開看

聯合聲明沒有點名受影響的演算法。[BleepingComputer](https://www.bleepingcomputer.com/news/security/anthropic-openai-confirm-flaws-in-cryptography-securing-the-internet/) 報導，Google 本週宣布 Chrome 將自 2027 年 3 月 15 日起，不再信任使用 ECDSA P-256 金鑰的憑證機構所簽發的憑證；密碼學家 Bruce Schneier 也在部落格更新中表示，可靠消息來源告訴他 P-256 已被攻破，但他同時提醒，密碼學界對「攻破」的定義與一般認知不同，他也不清楚技術細節。BleepingComputer 指出，Chrome 的調整是否與這次發現有關仍不清楚。

這些都屬於媒體報導與個人說法，OpenAI、Anthropic 與美國政府都沒有證實具體演算法。[Fortune](https://fortune.com/2026/12/05/anthropic-openai-post-quantum-cryptography-security-2027-nsa-cryptographic-research/) 形容這是兩家罕見的聯合聲明，並引述兩家不公開研究方法的說法。

## 我們的判斷：遷移時程提前才是最該看的訊號

以下是作者推論。兩家都說沒有立即威脅，卻把自家遷移從「數年後」拉到 2027 年上半年，關鍵系統還要更早完成；聲明也提到「美國實驗室不是唯一的研究單位」，意思是同樣的發現可能被其他人獨立做出來。對企業與開發者來說，比較務實的做法是現在就盤點系統裡用到哪些公開金鑰演算法與憑證，特別是難以更新的韌體與硬體，而不是等官方點名哪個演算法出問題才開始動。

## 接下來看什麼

- 官方是否公布受影響的演算法與影響範圍。
- 瀏覽器、憑證機構與雲端服務商的後續調整與時程。
- 其他 AI 實驗室是否揭露類似發現，以及美國政府對前沿模型密碼學能力的管理措施。
