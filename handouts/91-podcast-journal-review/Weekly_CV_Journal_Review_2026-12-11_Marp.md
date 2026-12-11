---
marp: true
theme: default
paginate: true
size: 16:9
style: |
  section {
    font-family: 'Microsoft JhengHei', 'PingFang TC', sans-serif;
    background-color: #ffffff;
    color: #2d3436;
  }
  section.lead {
    background-color: #1a2740;
    color: #ffffff;
  }
  section.lead h1 { color: #ffffff; font-size: 2.0em; border-bottom: none; }
  section.lead h2 { color: #b0c4de; }
  section.lead h3 { color: #ffffff; font-weight: normal; }
  section.lead p, section.lead strong { color: #dfe6e9; }
  section.lead a { color: #ffd166; text-decoration: underline; }
  section.lead blockquote,
  section.lead blockquote p,
  section.lead blockquote strong { color: #2d3436; }
  section.divider {
    background-color: #0072bc;
    color: #ffffff;
    display: flex;
    flex-direction: column;
    justify-content: center;
    align-items: center;
  }
  section.divider h1 {
    color: #ffffff;
    border-bottom: none;
    font-size: 2.4em;
    text-align: center;
  }
  section.divider h2 {
    color: #ffffff;
    font-size: 1.5em;
    text-align: center;
    font-weight: bold;
  }
  section.divider h3 {
    color: #ffe082;
    font-size: 1.2em;
    text-align: center;
    font-weight: normal;
  }
  section.divider p, section.divider strong { color: #ffffff; }
  section.bignum {
    background-color: #1a2740;
    color: #ffffff;
    text-align: center;
  }
  section.bignum h1 { color: #ffffff; font-size: 3.5em; border-bottom: none; }
  section.bignum h2 { color: #b0c4de; font-size: 1.3em; }
  section.bignum p { color: #dfe6e9; font-size: 1.0em; }
  section.bignum strong { color: #ffe082; }
  h1 { color: #ba181b; border-bottom: 3px solid #ba181b; padding-bottom: 0.2em; }
  h2 { color: #0072bc; }
  h3 { color: #555555; }
  a { color: #0072bc; }
  table { font-size: 0.68em; width: 100%; }
  th { background-color: #0072bc; color: white; padding: 6px 10px; }
  td { padding: 5px 10px; }
  tr:nth-child(even) { background-color: #f0f4f8; }
  blockquote {
    border-left: 4px solid #ba181b;
    background-color: #fff5f5;
    padding: 0.5em 1em;
    font-size: 0.9em;
  }
  pre {
    background-color: #f5f6fa;
    color: #2d3436;
    border: 1px solid #dcdde1;
    border-radius: 8px;
    padding: 0.8em;
    font-size: 0.68em;
  }
  pre code { background-color: transparent; color: #2d3436; }
  code { background-color: #f1f2f6; color: #2d3436; padding: 2px 6px; border-radius: 4px; }
  strong { color: #ba181b; }
  footer { color: #787878; font-size: 0.6em; }
  section.small-text { font-size: 0.74em; }
  section.abbr { font-size: 0.64em; }
  section.ref { font-size: 0.6em; }
  section.ref h1 { font-size: 1.4em; }
  .qr {
    position: absolute;
    right: 40px;
    bottom: 80px;
    text-align: center;
    font-size: 0.65em;
    color: #555;
  }
  .qr img { width: 110px; height: 110px; border: 1px solid #dcdde1; }
footer: '謝慕揚 MD, PhD, FESC | Weekly CV Journal Review | 2026-12-05 ~ 2026-12-11'
---

<!-- _class: lead -->
# 每週心血管期刊文獻回顧
## Weekly Cardiovascular Journal Review
### 2026-12-05 ~ 2026-12-11

**讀書會共筆整理人：謝慕揚 MD, PhD, FESC**

涵蓋期刊：NEJM｜Lancet｜EHJ｜JACC 系列｜Circulation 系列｜EuroIntervention

📱 每篇 Top Pick 附 QR Code，可掃描跳轉原文

---

# 🎯 本週主題與固定欄目

## 預防與時序 (Prevention & Timing)

**本週六大固定欄目**：

1. ⭐ **Top 5 Picks** — 跨期刊精選
2. 🫀 **TAVI Section** — 本週 TAVI 重要文獻
3. 🔧 **TEER Section** — 二尖瓣困難解剖與退場策略
4. 📚 **Honorable Mentions** — 其他值得讀
5. 🔬 **Case Reports** — 結構介入併發症與救援 × 5
6. 📖 **參考文獻 + 縮寫對照**

> 主旋律：**把決策時間軸拉長、把風險看成連續而個體化的**——一級預防新指引、TAVI 與 PCI 的時序、SCAD 復發、MFR 個體化。

---

# ⭐ Top 5 Picks 一覽

| # | 試驗 / 主題 | 期刊 | 方向 | 關鍵數字 |
|---|------------|------|------|----------|
| 1 | **2026 ACC/AHA 一級預防指引** | JACC/Circ | 💡 指引 | PREVENT 取代 PCE；選擇性 CAC；aspirin 選擇性用；全生命週期 |
| 2 | **TAVI-PCI** 時序 RCT | NEJM | ➰ 非劣 | 先TAVI vs 先PCI：22.2% vs 24.2%，P<sub>noninf</sub><0.001 |
| 3 | **SCAD 復發風險評分** | EHJ | 💡 分層 | 5年復發 15.4%、MACE 19%；20年內不歸零 |
| 4 | **AFTER** 急診AF工具 | EHJ | ✅ | C-statistic 0.93；最低4層零死亡 |
| 5 | **REFINE PET** 個體化 MFR | JACC | 💡 | 年齡/性別校正百分位；Q1 vs Q4 HR 3.27 |

> **Pearl of the Week**：一級預防不再只問「十年風險幾趴」；REFINE 不再用一條 <2.0 切所有人；TAVI-PCI 說「先做哪個都行」——但記得那是**非劣，不是先 TAVI 較好**。

---

<!-- _class: divider -->
# ⭐ Top 5 Picks
## 逐篇詳解

---

# Pick 1｜2026 ACC/AHA 一級預防指引

## [Khera A, et al. J Am Coll Cardiol 2026;88(23S1):e3873](https://doi.org/10.1016/j.jacc.2026.08.038)

| 項目 | 內容 |
|------|------|
| 文件 | 退役並取代 2019 版；JACC 與 Circulation 同步刊出（+ at-a-glance、User's Guide） |
| 風險評估 | **PREVENT 方程式取代 Pooled Cohort Equations**；選擇性用 **CAC**；邊緣/中度風險用 risk-enhancing factors 輔助 |
| Aspirin | 重申**僅選擇性使用**作為一級預防（routine、尤其高齡弊大於利） |
| 主軸 | **全生命週期、及早行動**（從兒童到老年的 CV 健康） |

> 💡 PREVENT 通常給出**比 PCE 低的估計風險** → 連帶改變「誰該開始 statin、何時討論」。臨床要熟悉新方程式。

<div class="qr"><img src="data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAMYAAADGAQAAAACh4MLwAAABQUlEQVR42u1YQYrEMAwz4wfMk/L1PKkPCHhkyYW9dGEviw4TQmmai7BlWW7Uwzrxvfn15gqsrB3vSnx4V59jnVc8rf+6AbYFjFkCtnHEC54m2BClBJhYApZXpBe2CAStNlD5YVsNTKxzwtZ8u5jWDl058Y11SmzaRnWqxTwqhqMuLnyLFpCI8/NoEzcIiOoUz6CYmMQNJUBILSMp7fXJabcD8o1FiiM6l0mdHhIsyLdb6FziBrL17l4v7fXhm9LaDoTau49PnV6z2RdqBMSEb7XVT5MRAyorvo2lHL4NVJtev+WRwDfhTKee1ZS73e/UhUtO95BtbMky8yFCWGymPrOM5iz6ydYQenIbvsn3KnraJ7zmBXVSL77d2KJVt8bFmWG7Ha+MnBPf2BFkgFELPv6NcxZfCK/D6DQvfP9k/fHmA2E94y5GQu1KAAAAAElFTkSuQmCC"><br>📱 Scan DOI</div>

---

# Pick 2｜TAVI-PCI — 先瓣膜還是先冠狀動脈？

## [Stähli BE, et al. N Engl J Med 2026;395(23):2319](https://doi.org/10.1056/NEJMoa2606924)

| 項目 | 內容 |
|------|------|
| 設計 | 國際、開放標籤、非劣性 RCT；歐洲 48 中心；非劣界值 6.6 pp |
| 族群 | n=986（先 TAVI 498／先 PCI 488），嚴重 AS 合併 CAD |
| Primary（1年複合：死亡/MI/缺血驅動再血運重建/瓣膜·手術·心衰再住院/大出血） | **22.2% vs 24.2%；RD −2.0 pp（−7.4~3.4），P<sub>noninf</sub><0.001** ✅ |
| 時序 | 兩術間隔 27 天（先TAVI）vs 13 天（先PCI），不具臨床相關性 |

> 💡 時序可依個案彈性安排；先解決瓣膜是合理且不劣的策略。**是「非劣」、不是「先 TAVI 較好」。**

<div class="qr"><img src="data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAMYAAADGAQAAAACh4MLwAAABP0lEQVR42u1YQQ7DMAhDywPypHydJ/UBkRg2dD110i6TD41YtTUXy4Axs7g5256brzeH5RkHIhALv23tl92df90ATGIc+TnWCB944rsItmRpNDCzGeRQCVs4CGROJbEB0hDDhnrjE/DO2tPAVn26PiHUp318z+iGLXXRyGniselgjwg3WlUlp2iE8IS3EYkzJVkkp55IIGtBSODNVXg7lW1bxgKBLEKZPi3erpyqaEg2QjI2wV4nNITqjTN0Vatuap2Q9pK0Erea+zr1RlSZSi+QUvVGeI2tekHGW/ZooAu+/JIIb2mKQNelb0L1NihxrW98CTHR8SF048S2Qshbnv6tphUtXBxiexacUjSwGUr7AhJKd9QvpXaZGltwv2p7Vs0p8gbStPZ6LM6cp2WDQ6xPaY2sN2ilPev5J+unmzd9OOvv8UuJ5wAAAABJRU5ErkJggg=="><br>📱 Scan DOI</div>

---

# Pick 3｜SCAD 復發風險評分（Mayo）

## [Tweet MS, et al. Eur Heart J 2026](https://doi.org/10.1093/eurheartj/ehag914)

| 項目 | 內容 |
|------|------|
| 族群 | 1,042 人（女性 1,000／男性 42），首發平均 46.6 歲 |
| 結果 | 30天 MACE 3.5%；**5年 MACE 19%、復發 SCAD 15.4%**、TVR 9.6% |
| 復發時序 | 第一年 ~6%、之後 2–4%/年；**找不到零風險期**，最長間隔 20 年 |
| 評分 | 結締組織病+2、冠外血管異常+2、高血脂+1、首發LAD −1、CABG −2（C-stat 0.61）；基因加成（PHACTR1 0.62、多基因 0.65） |

> 💡 SCAD 不是一次性事件——**長期追蹤、控共病與血壓，不能因過幾年就鬆懈**。

<div class="qr"><img src="data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAMYAAADGAQAAAACh4MLwAAABPElEQVR42u1YwQ0DIQyLygCMxOqMlAGQ3CTmUD9XqZ/Kj0M8OPGxHDsxZ7hZy56brzdusZqP1WfDhI/8trFedrf+dRPYRmBstVHY8uAq2IKl5ha8LbNV5yaFLRjDtISniC0hRWVdCxsI6cAT0tv26dlCPj2L2E530ahp4LFsbki6OmKr6A2TXDU3YrOAp1PTNGZ9RA9J3mZT8sL6aCYELIKNAuNmTVV6CEpdPega1rcpVPTmdnovixtnHd6Cq1Jd8ZbzdOjoLV3QwWHKswxvmdkSjI1LcpDJluVTzMpvV15ynXk66YjKJGlYHb1lKcuhNa2qFXcI5ZAaCszkEMqWV36r/sbpAKncm4+FTEfbsx1abxnX09vGVjO08hvU3lk7WE6GpWVieuNsDTvkWxVSPmXXZQ9RmgvPn6xfb94o7dk79G6E3wAAAABJRU5ErkJggg=="><br>📱 Scan DOI</div>

---

# Pick 4｜AFTER — 急診 AF 的安全離院工具

## [Atzema CL, et al. Eur Heart J 2026](https://doi.org/10.1093/eurheartj/ehag763)

| 項目 | 內容 |
|------|------|
| 設計 | 多中心前瞻驗證；加拿大 9 家急診；以主診斷 AF 成人 |
| 族群 | 877 人；中位 71 歲、50.5% 女性；30天死亡率 1.4% |
| 結果 | **最低 4 個風險層無人死亡**、最高層 4.6% 死亡；AFTER **C-stat 0.93（0.90–0.96）** > 醫師 0.88 |
| 關鍵 | 醫師在前 4 層普遍**高估**風險 → 不必要住院 |

> 💡 可辨識一大群能由急診安全離院的 AF 病人；對急診壅塞與住院決策有參考（需本地驗證＋門診追蹤）。

<div class="qr"><img src="data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAMYAAADGAQAAAACh4MLwAAABQUlEQVR42u1YuQ0DMQwT4gE8klb3SB7AgCKSd+mSIkXAIsbhcIEbQhIfJerNOfG/+Xizo8/YcWbVzn7jd+R5xLvzq5vGlo1x7Gw8g3jx3i7YiGqxehmzceLDCBu6uYgw7bBVAyuMmRk2zhiwoW7Tat7E03w9RjzVaQ2JLHbzUheTeZsLD7Fp9o6Nvo1b4oZwAqRJTxfUgxqCnlJGmhEu87bRTTS0DWuuY1Q3GRawdQ0pKdATHy7IRg+GjdVz4UKoUDcXyggbuaBhY2gKFtClp8xsUjmEt4bngo0eShkJmekhSBvtDUUjxiQ01IWnVeKp/FSWaoOtxTZkqcX0G6KDVQ7BLhMvx7fLb0wg2rms9ixFOE2dT0bS9sdlQWXMsMK29aHShdd+eiXeog6X2Z5124EXFy6eyg6wnPp4/f//qm9unn4pz1q/iPfFAAAAAElFTkSuQmCC"><br>📱 Scan DOI</div>

---

# Pick 5｜REFINE PET — 個體化心肌血流儲備

## [Joseph L, et al. J Am Coll Cardiol 2026;88(23):2516](https://doi.org/10.1016/j.jacc.2026.09.1867)

| 項目 | 內容 |
|------|------|
| 設計 | REFINE PET 登錄（24,820 人、12 中心）；分位數迴歸建年齡/性別校正 MFR 百分位 |
| 結果 | 四分位強預測 MACE；**1年 Q1 vs Q4 HR 3.27（2.80–3.82）**；百分位模型優於固定 <2.0 |
| 意義 | 同一個 MFR 數字，對不同年齡性別風險不同 |

> 💡 把 MFR 從「一條固定線」改成「年齡/性別校正百分位」——呼應本週「個體化、連續風險」主旋律。

<div class="qr"><img src="data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAN4AAADeAQAAAAB6HIMaAAABjklEQVR42u1YwW3EMAwT6gE8klf3SB7AgCuScnqf9lMUZYEGuVwSf3g6iqQc5/Njx//i9xZX5NFWniNi5GO+xqsY+y2+OH5jMdGOhJdoo+f31I9o+VmmaLOM7UyUN69n7n5UamO0B9cFJsQfQDtJ2rpxRltEBRmAlphteStNGK+nrybcQ/8+VK1feXNEOymwY/NehaUSm9aWSluSm5jxCDUzrW0jdaOn2ALzISVM0QJbbMoXriy1+s6ztrCDtLCITSkoSnTXLsva9jRc2C77KwjetLbwL6IFddc1MtPaQgFYXvgXOTDP8uWtnBfwZMRP05nqLVsMvaZ7BUhb3kKyNq0BzXUJ7JnBSNSheady47KddELwpFoA+RTZFS3KS+ENeoRMzZMJJQjstVNRwVVvS7h4XjIczju+vGWgVbzRe18vo5094ZaT72j2cxlx0x18861m3vnkcNpu2KK9ux8YH5QTfHn7uvvBZF5RwXxnqVdg+DA13z3G0a6USRxsp8gQNubwSra+c9n/lvsPLb4DIpmO9e7mF2kAAAAASUVORK5CYII="><br>📱 Scan DOI</div>

---

<!-- _class: divider -->
# 🫀 TAVI Section
## 本週 TAVI 重要文獻

---

# TAVI #1｜TAVI-PCI 時序（詳見 Pick 2）

## [Stähli BE, et al. N Engl J Med 2026;395(23):2319](https://doi.org/10.1056/NEJMoa2606924)

- 嚴重 AS 合併 CAD，**先 TAVI 不劣於先 PCI**：1 年複合終點 22.2% vs 24.2%，P<sub>noninf</sub><0.001。
- 對結構介入團隊的意義：**AS＋CAD 的處置順序可依個案安排**；先解決瓣膜（改善血流動力學、便於之後經瓣膜處理冠狀動脈）是合理策略。
- 但穩定冠狀動脈病灶是否真需 PCI，仍回到個別適應症判斷。

> 第一個隨機回答「先瓣膜還是先冠狀動脈」的大型試驗——給了術者彈性的證據。

<div class="qr"><img src="data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAMYAAADGAQAAAACh4MLwAAABP0lEQVR42u1YQQ7DMAhDywPypHydJ/UBkRg2dD110i6TD41YtTUXy4Axs7g5256brzeH5RkHIhALv23tl92df90ATGIc+TnWCB944rsItmRpNDCzGeRQCVs4CGROJbEB0hDDhnrjE/DO2tPAVn26PiHUp318z+iGLXXRyGniselgjwg3WlUlp2iE8IS3EYkzJVkkp55IIGtBSODNVXg7lW1bxgKBLEKZPi3erpyqaEg2QjI2wV4nNITqjTN0Vatuap2Q9pK0Erea+zr1RlSZSi+QUvVGeI2tekHGW/ZooAu+/JIIb2mKQNelb0L1NihxrW98CTHR8SF048S2Qshbnv6tphUtXBxiexacUjSwGUr7AhJKd9QvpXaZGltwv2p7Vs0p8gbStPZ6LM6cp2WDQ6xPaY2sN2ilPev5J+unmzd9OOvv8UuJ5wAAAABJRU5ErkJggg=="><br>📱 Scan DOI</div>

---

# TAVI #2｜TAVI 後心衰預測：Barthel + LAVI

## [Circ Rep 2026;8(12)](https://doi.org/10.1253/circrep.CR-26-0149)

- 日本單中心 193 例；術後 1 年內 10% 發生鬱血性心衰 (CHF)。
- **術前 Barthel Index 低、術後左心房容積指數 (LAVI) 高**各自獨立相關（BI HR 0.96、LAVI HR 1.01）；切點 BI 70、LAVI 64.1 mL/m²。
- 「低 BI＋高 LAVI」組 CHF 無事件存活最差（校正 HR 5.08，1.67–13.71）；合併判讀優於單一指標。

> 💡 TAVI 選病與追蹤除了瓣膜與左心室，**功能狀態 (BI) 與左心房重塑 (LAVI)** 是便宜好取得的風險加權。

<div class="qr"><img src="data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAMYAAADGAQAAAACh4MLwAAABRUlEQVR42u1YS67DMAhE9QF8JF+dI+UASJQZSHat9DZPs6iVRVNvRjAfiOWHE/a7+XpzWZ2VvjLriZ14txMv+3T+66awnQQqj+22fV2nENafItiqSgOJqNZlSw6bhwGVHjarhmZWW1MKG/hWeBIqIPd0+EadXud5hHQ6EsAPQNq3u6jwDf5GnH6/pkjd4lFEla5czo6Ov3UoVDfj8V6ZuhXZ2tmaaVU64NTQacDTTsGLsRRX4RuwoVDtb/ReGb7BeGFr6KPdyaXEt0FIzY4uJLAhQ40i7eaq8S0xv3UueI8lKrmwOX7QPbqhSyiz6BuUJxHK8I3OxmXBmacYQtTmkG4ow1Rnl+k9ixk6QjAdvvXcyyTFxMsua+0LwDNlPCaGbXGwbK9Tw5aTpN6Jr7XXo6d3f2Xmt9mz+NmhNxqhOeT3JevPN2+XDeW2dXQgqwAAAABJRU5ErkJggg=="><br>📱 Scan DOI</div>

---

# TAVI #3｜TAVR 冠狀動脈阻塞的兩個警訊

## 機轉不只「瓣葉蓋住冠狀動脈口」

| 機轉 | 案例 | 連結 |
|------|------|------|
| **外部受壓**（R-ACAOS 動脈間走行） | 瓣膜展開時近端 RCA 受壓，IVUS 證實，預置導線 bailout PCI 救回 | [DOI](https://doi.org/10.1016/j.jaccas.2026.111248) |
| **延遲性竇部封存**（ViV＋BVF） | BVF 改變瓣膜幾何 → 延遲 sinus sequestration 與冠狀動脈阻塞 | [DOI](https://doi.org/10.1002/ccd.71077) |

> 💡 術前 CT 要把**冠狀動脈起源異常、ViV+BVF 的竇部-冠狀動脈高度關係**納入阻塞風險評估，並預先規劃冠狀動脈保護。（詳見 Case #1、#2）

---

<!-- _class: divider -->
# 🔧 TEER Section
## 二尖瓣困難解剖與「TEER 失敗後怎麼辦」

---

# TEER #1｜鈣化瓣葉的雙夾「三明治」策略

## [Liu M, et al. JACC Case Rep 2026:111368](https://doi.org/10.1016/j.jaccas.2026.111368)

- 55 歲、末期腎病透析、持續性 AF；嚴重混合型功能性 MR（4+），P2 有 7×10 mm 鈣化結節。
- 技巧：**在鈣化節兩側各放一夾、不去抓鈣化節本身**（sandwich）→ 殘餘逆流 1+、平均壓差 3 mmHg。

> 💡 瀰漫瓣環/瓣葉鈣化使直接抓取困難時，**繞開鈣化節、以兩夾夾住兩側正常瓣葉**是可行解法。

<div class="qr"><img src="data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAN4AAADeAQAAAAB6HIMaAAABkElEQVR42u2YUW7EIBBDR+UAHImrcyQOgDQ7tmG3P92fqqo/FkVREn4s4nljiPx57PhM/m5yRY2WiWuNXCN64lOM/RVvxn9MltqRkDpLbSl8Kq/vnmpLZFv1B0rwxH3htTmrzblrYftM+sFd7bf7Dmu1Zz1zqr4Sz7a+JRPw91+XLxPugHX7FBwO3hzVzjxLGiG1K2BdT7UsqARsSyReN8gAD3tW2RbBukg7dk8suKkTsgxQUksz3TrZKVyZ8Gq75YGE7J6wrqsTyqLkWFkiToPotk6YoZ7LBgEUkAymVQZ5uY+B8VBqgx42JRgjIuMBPXDJ4Lu2pNYFWqSxE9ggQhxrtLHIYJsY2X/Ry0K+hYFtE6PkhXIjm1q4Vtk4TGCwUYCUk007L3PC6WvCgnWVka6BQtPWbBvzVn0BL8cS4dsdNLhD33fLo/Dguy8jCkphu+cJtkxQaFRlaeOjy/msZis3Iidcshmf1bR7sMCKs/XtUXvOwdYJ5Na+XXHvUxnSlrdigva58q3zLvJz5P43kw+1BarN4xOYjQAAAABJRU5ErkJggg=="><br>📱 Scan DOI</div>

---

# TEER #2｜TEER 失敗後的經導管置換

## [Panday SR, et al. JACC Case Rep 2026:111754](https://doi.org/10.1016/j.jaccas.2026.111754)

- 91 歲男性、嚴重次發性 MR、手術極高風險；**緣對緣修補解剖上不成功**後，以 exceptional-use **Cardiovalve** 經股經中隔 TMVR。
- 結果：植入成功、僅微量至輕度瓣周漏、平均壓差 3 mmHg；1 年獨立生活、frailty 與症狀改善、無心衰再住院。

> 💡 **追隨未矯正瓣膜病灶而惡化的 frailty 可能可逆**——選病看「功能軌跡」而非只看年齡；TEER 失敗後專用 TMVR 是新興補救。

<div class="qr"><img src="data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAN4AAADeAQAAAAB6HIMaAAABkUlEQVR42u1YwW0DMQwT6gE8klf3SDeAAUUk7bt+mk9RlI8Yh+BifxiGoihH/rxWfA5/d3hFrXaNzNmwMVZPbNXLV7xZ/3FYaAtntpwFrwDzF4yCXfueaAtnu0BvdNCLh1+N0dZnrD5LBrXjjhZ8jtIA5BrWaJN/vWSwQjK21e32hO+PrydoFUgYwoQGbntzRFuVNSVXKXYFVeGphEJLPajQqNhCyzZhqYRCSOnKwSCGkDlYekIhBLcXGC6etx56enoCyQx2h2J60sqmbZXBctEaDs9wBlslhDqvsk0eTzBVwklfimGEmvAEV90Wq7IsoEXFgWpXbtm2NsjHx1y5HdsESLIaBB14GOs2FW8WU65vL1MGI7cstJ1qlm8Go0rjxPLbHyy5ZTYYCo16hzZcMxhlcGYcdl50B9dUIx9Y6mg7Nlj77ak1GC9Gsyu857In6za1iUzjmZclFk/F2eqWxkU3QGCYYtv7Zmmo3O4A6ZsTdE3HeYH0Ztrf1ew0vluw633CyQnR85iD8RT5uXL/q8MXqoqNqOo2oM0AAAAASUVORK5CYII="><br>📱 Scan DOI</div>

---

# TEER #3｜PASCAL 失敗後的微創外科補救

## [Chubachi F, et al. Catheter Cardiovasc Interv 2026](https://doi.org/10.1002/ccd.71076)

- 79 歲男性、前交界腱索斷裂致嚴重 MR；PASCAL M-TEER 後**持續溶血＋殘餘嚴重 MR**。
- 經右小切口**全內視鏡**安全取出 PASCAL，以人工腱索＋瓣環成形修補。

> 💡 TEER 失敗（溶血、殘餘逆流）後，**微創外科取出裝置＋修補技術上可行**；選 TEER 時仍要保留未來外科修補的可能。另有三尖瓣 TEER 於 Anderson-Fabry 病一例（[Kardiol Pol](https://doi.org/10.33963/v.phj.116180)）。

<div class="qr"><img src="data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAMYAAADGAQAAAACh4MLwAAABP0lEQVR42u1YQQ7DIAyLxgN4El/nSX1ApCx2gJ06aZfJhyJU0XKxHMdJanGz3J6brzeX5WoxrecO74F3G/6yu/Wvm8Q2EmOLADaAxDk/imBLltplbpakAdtlTQsbnkldHvSwgbSkLiUnhQ16A115mKGlN+YpsdUWytNaQFjUbXdR0Rusw40xPa8iMUUWMJS9XG6o6I1cNapueYhSTL2I6jNtJFgg4CciemMcGw+0lKmit0Ry4bkKPbxXR29RuVlhzYbElfKUhX5VhwWsh0yeGvN0VCsipDeqK3YoT17IeEiFFdQFA6rDW2NYuQepCx1/44wwViWl8MT6kOpAqpjqzDJrzqLSMiPYk+vk6Z5fTlFQ6t9GtR9+9NZDbc5iRZilOrE5C/ZLYKbDG2erDenMg0pz1qdsVXB1/O35k/XbzRv08tRz7cOehwAAAABJRU5ErkJggg=="><br>📱 Scan DOI</div>

---

<!-- _class: divider -->
# 📚 Honorable Mentions
## 其他值得一讀

---

<!-- _class: small-text -->
# 📚 Honorable Mentions (1/2)

| 主題 | 重點 | 連結 |
|------|------|------|
| **LBBP vs RVP 長期預後**（JACC Clin EP） | 1,128 人追蹤 3.2 年：複合終點 **22% vs 36%**、死亡 14% vs 23%、心衰住院 12% vs 20%——LBBP 全面較佳 | [DOI](https://doi.org/10.1016/j.jacep.2026.11.007) |
| **結晶 vs 非結晶 paclitaxel 球囊**（EuroIntervention） | 21 RCT、3,058 人：TLR（OR 1.03，NS）、LLL（NS）**兩劑型無差異**——選 DCB 不必糾結結晶型 ❌ | [DOI](https://doi.org/10.4244/EIJ-D-26-00915) |
| **PVC 負荷預測 VT/VF**（JACC Adv，ICM） | 14,152 人：前30天 PVC ≥10% → VT/VF HR 3.4；近90天 ≥10% → 次30天 IRR **13.2** | [DOI](https://doi.org/10.1016/j.jacadv.2026.103597) |
| **STRATIFY-HFpEF 評分**（JACC Adv） | 11,873 人：8 項可調整變項建分（C-stat 0.71），分低/中/高風險 | [DOI](https://doi.org/10.1016/j.jacadv.2026.103609) |

---

<!-- _class: small-text -->
# 📚 Honorable Mentions (2/2)

| 主題 | 重點 | 連結 |
|------|------|------|
| **C-TRACT 生活品質**（Circulation） | 血栓後症候群＋髂靜脈阻塞 196 人：髂靜脈支架 24 個月 QoL 優於標準治療（63.5 vs 53.0） | [DOI](https://doi.org/10.1161/CIRCULATIONAHA.126.083155) |
| **ENDOCPULM：TPVI 後 IE**（Circ Interv） | 1,200 例：IE 5.4%（中位 3 年），死亡 HR 20.41；**MELODY 5年 12.5% > SAPIEN** | [DOI](https://doi.org/10.1161/CIRCINTERVENTIONS.125.016297) |
| **免疫媒介心肌發炎影像**（Circulation，AHA 聲明） | 多模態影像（CMR mapping、PET）＋生物標記的表現型導向框架 | [DOI](https://doi.org/10.1161/CIR.0000000000001487) |
| **第五版 MI 全球統一定義**（Lancet 評論） | 原發/次發/手術相關三類、性別特異 troponin 門檻；討論全球落地 | [DOI](https://doi.org/10.1016/S0140-6736(26)02414-1) |

---

<!-- _class: divider -->
# 🔬 Case Reports
## 結構介入併發症與救援 × 5

---

# Case #1｜R-ACAOS 病人 TAVR 時右冠受壓

## [Yang S, et al. JACC Case Rep 2026;31(49):111248](https://doi.org/10.1016/j.jaccas.2026.111248)

- 86 歲女性，嚴重 AS；CT 顯示右冠起源於左冠竇、近端走行於大動脈間（R-ACAOS interarterial）。
- 擔心受壓 → **術前預先建立 RCA 保護**；瓣膜展開時嚴重近端 RCA 受壓，IVUS 證實管腔受壓變形，經預置導線 bailout PCI 恢復血流。

> **教學點**：R-ACAOS 的冠狀動脈阻塞機轉是「**外部受壓**」而非典型瓣葉蓋口；術前辨識＋預置保護導線是關鍵。

<div class="qr"><img src="data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAN4AAADeAQAAAAB6HIMaAAABkUlEQVR42u1YS24DIRRD5QBzpFydI3EApFd/3oy6aTdVVS+CRhGBLBzGz89m1PfjjPfm7zb3wJibv5pceJ2ruITJx/hh/Mcm0L6EcwEePvUPMCmsZ6Ilzq3JtaZOGF9nNNoXjhRoQQOspKM1i8lYwk5GW3r1pgGgutxSeWtNeH19cjXBY1MQDmDXmo+8JaJFZVG+yoU2BjCTFZlM0JGCDxIuKy3Qqk1EogVCne2Qgi1WHA85lLdAKI0l4EMmUMGgZpkKZhE4l+VrScpWapWVMR9/4pxrCX+o3hLbpUYmqNaEUCYQXpeY2i4FweBDz/Z2ttNM2J5UrE+4QQ6pwTq5TOB7n6qsuhuEFTjU1bC4ZMM02Ihze1l1LhMNOO/EFtp59bSndUZzTMtkgvpXB5wjr9uWLNUxutaeEMHuEJvQ2yi2sbEHi1WwsqdVljxXt7bwXPbkx+k2UZWceW0YnHGcepLvE1xx7BS715PvapoMJnCwq3nqy+Ig7U2/qzFp2df23XxjNaGTb4ttbop8X7n/1eYngMmRzrEP2g4AAAAASUVORK5CYII="><br>📱 Scan DOI</div>

---

# Case #2｜ViV-TAVI + BVF 延遲性竇部封存

## [Continisio S, et al. Catheter Cardiovasc Interv 2026](https://doi.org/10.1002/ccd.71077)

- 外科生物瓣失敗行 ViV-TAVI；為改善擴張、減少 patient-prosthesis mismatch 而做 bioprosthetic valve fracture (BVF)。
- BVF 改變瓣膜幾何與瓣-主動脈關係 → **延遲性竇部封存 (sinus sequestration) 與冠狀動脈阻塞**。

> **教學點**：ViV＋BVF 雖改善血流動力學，但**升高冠狀動脈阻塞風險、且可能延遲發生**——預評估竇部與冠狀動脈高度、備妥保護。

<div class="qr"><img src="data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAMYAAADGAQAAAACh4MLwAAABSUlEQVR42u1YO25DMQwT6gP4SL66juQDCHBF0q/tkg4dCg4xguQ9eCEk8aPEeXEq3je/3uzoM/aq/pmn5sF7rPqIV+e/bhrbaoxjR83E816j37cLtq7SOFkBYF23xjmssBFVzOwHO2wYPSIML2yYt5NsK+jgNG+Xp18fI57qdB/RVoC86mIybzOD9CxWTJw1qVuj0neQqiEx8cAWt5XJZgIbDMKDCwAGRiz1t3zqBpNCraS9lJQcNlw4YAFV95E4H69vVJyxnrdk9YywYdLAU3kWhc6FCzBTEUGm0PBcsF0nXWolHIFS7OMLFN58sB0XnlJ7wVNgu3Jngy2V2eAO0hDRwSiHcE04MlOfXUb57aZK5vPw0RCFkBvF47EJs32hVECjHLK++0gZKRmZ0w4oEdZq77ZnMfRqE/Thwg+eMi8Zef37/6q/3HwCAhXH3QfbXdcAAAAASUVORK5CYII="><br>📱 Scan DOI</div>

---

# Case #3｜PFO 關閉術後早期主動脈侵蝕

## [Haddad RN, et al. JACC Case Rep 2026:111822](https://doi.org/10.1016/j.jaccas.2026.111822)

- 44 歲男性，35 mm Amplatzer PFO Occluder 關閉術後 **5 天**出現胸膜炎性胸痛與發炎徵象。
- TEE 證實**主動脈侵蝕合併 aorto-LA 瘻管**，緊急外科修補。

> **教學點**：PFO 關閉與 ASD 不同，短主動脈 rim 非公認危險因子；**術後新發胸痛/心包積液要警覺裝置侵蝕**，即使血流動力學穩定也要早期影像。

<div class="qr"><img src="data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAN4AAADeAQAAAAB6HIMaAAABjElEQVR42u1YsW0EMQwT4gE8klfXSB7AgCKR8v83nyYIwuKNK+7shuBRFGWL9+vY5/B3h9tyjYgRPvaKvWxGbdk6X/bD+o/DRLuioBbaY+sij9zXRJs0JquFMDzA8Ng2lNGG92cSq48Wik2oJVeTRks+bTrrK6gKUbTwhL1eH11PuCvfT9Hr42Fvimg9mlIzot1W0tVEi4KK8oSsr/pMhutziqI9dLBJp11n0nhFlZA4k0/+fXQHiFnTE6LKCpTi7xfyKOmKKmFRqLRc2Bd3RJXA5tUtLIreIVtl6bQsK7QwKKH8IWQd7EbE1sB1Bk1uCxjoLUo3XFfYb0lmRRoqFgyrctsqHbt32spEU40TsEGxZRGzG4RoYkRTYAxjgKSSRasMOeEZvZRTDaYbBAOO6k78skpgg+BsDosw3e7AxbK6Iw/vQHTnspcewTlCVQl9V8Ogy8DAR/g+wZBtAq57k6TwXc2ZCGN9ayer20aLNuEcKoUTY4eE7mWAPWTvE55NwR+6FZ4iP1fuf3T4DWmnqtblp3FuAAAAAElFTkSuQmCC"><br>📱 Scan DOI</div>

---

# Case #4｜CPR 致血管外 ICD 導線移位、不當電擊

## [Constantino T, et al. JACC Case Rep 2026:111536](https://doi.org/10.1016/j.jaccas.2026.111536)

- 28 歲女性、多形性 VT 植入**血管外 (extravascular) ICD**。呼吸停止接受 CPR 後，胸骨下導線因無遠端固定而**向尾側移位扭折**。
- 感知 R 波 4.2 → 0.3 mV，兩週後連續 3 次 40 J 不當電擊。

> **教學點**：血管外 ICD 胸骨下導線**無遠端固定**，CPR 後可能移位→持續過度感知與延遲性不當電擊；**任何急救後應影像檢查導線並 interrogate 裝置**。

<div class="qr"><img src="data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAN4AAADeAQAAAAB6HIMaAAABi0lEQVR42u1YwW0DMQwT6gE8klf3SDfAAapIypd+2k8LlI8YRuCc82B0FCkp8vt1x/vyd5dX1BpX/WoPPFj3TDyqw0f8sP7jstCuQj1yF8765D+oQ9ZzT7QVxopt7XsivNj4ao0Wrz4KMKLqjjYzJohMzNZoU6/+ZBlpbMtbacL6un01QYsIS8SA/JE3R7S7pEB0FWMr16LEwZUJhTbF20tKW2hpE5ZoRVSI2EScpWa2XqbYakNyxYdpytuRzVtK7gZpZcGWmtDKgMAyziSwKxPazmC4ufNogi8TSF0SQEyAC5uihXalJCvEBNqZK9r1yAJtF/J72zJBdUJbAwPLqsa2TkCKPTqAEncbexmrWRSNXX2N7tg8Y4tIPplFGhy/MNWE3VDVmh35tXVeGIREjMILd7Dt0A/UgXN0R2nqZa/eAX0Zoyo7du7LhPyIA5Fb97wp5x1yt3CeJ4gAyDJF23uytFTVKMWcq5roMV2oSKBZuM9qmgap/td1nnBqsODY9jAhrPX2PY//+8tPZP6Bz+S/uLYAAAAASUVORK5CYII="><br>📱 Scan DOI</div>

---

# Case #5｜接觸力感知 PFA 後食道潰瘍

## [Wang Z, et al. JACC Case Rep 2026:111662](https://doi.org/10.1016/j.jaccas.2026.111662)

- 68 歲男性、陣發性 AF 行 focal 接觸力感知 PFA 後吞嚥相關胸骨後不適。
- CT：食道夾在降主動脈與脊椎間、緊貼左肺靜脈前庭後方；內視鏡見多處表淺中段食道潰瘍，PPI＋sucralfate 保守治療痊癒。

> **教學點**：**PFA 降低但未完全消除食道傷害**；不利的主動脈-脊椎-食道解剖可削弱保護——**PFA 後吞嚥痛/胸痛應早期 CT 與內視鏡**。

<div class="qr"><img src="data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAN4AAADeAQAAAAB6HIMaAAABi0lEQVR42u1YwW0DMQwT6gFuJK/ukTyAAVUkdZd+2k9RlI8YRuLEH0KgSMqR368T78vfXe6oNXYM/JrnWnEl/qrzR/yw/uOy0M5CPXJl7T0Hzth19kRbZSy0VdixebgSpfZG2ziLD/5otwj8FNkXLXhLeOLt82mJVpowv25fTXjWjmJsKVgxoeXNEe3CV8ksxVa1BeBtWluYQkx5BMubQdimaC+6A8U2WVs1mmuXTSkt/bdUtzCHbW0huUUAqdmebLSwdV75FzSh2y3kEaZMIMJAo72cAu1m6rzCnF1Y4nftMpB2kAbiLSkxbZ2XqaDbTV7mq7dINeuOBzjLL8KTt1l0TfgveXvEW+NUw3yLXoMO0CkKs62CPRmM8YbgjecyjDnIM0vIOUf46i1xajQDBzo6pi3aHHe2uSkxj/Ps0DoWUlrlRvO5jDPO87CQzjPv6VSDkSft3xM44CRpEK29vmgFEgkhrmXM266tZOEu8jLnrSxsIDCsfiC11QTKGAfJ2WOaawZ7P7n/zeUnfxCHQr4Bh9kAAAAASUVORK5CYII="><br>📱 Scan DOI</div>

---

<!-- _class: divider -->
# 💎 整合 Take Home
## 本週 7 大臨床啟示

---

<!-- _class: small-text -->
# 💎 本週 Take Home Message

1. **一級預防換引擎**：PREVENT 取代 PCE、選擇性 CAC、aspirin 僅選擇性用；全生命週期、及早行動。PREVENT 通常給較低風險 → 影響誰該開 statin。
2. **TAVI 與 PCI 時序：先做哪個都行**：先 TAVI 1 年複合 22.2% **不劣於**先 PCI 24.2%（P<sub>noninf</sub><0.001）；是「非劣」非「較好」。
3. **SCAD 復發 20 年不歸零**：5 年復發 15.4%、MACE 19%；需長期追蹤、控共病，基因可細分風險。
4. **急診 AF 可安全分流（AFTER）**：C-stat 0.93、最低 4 層零死亡；醫師傾向高估風險。
5. **MFR 要個體化看（REFINE）**：年齡/性別校正百分位取代固定 <2.0；Q1 vs Q4 HR 3.27。
6. **電生理兩則**：長期 **LBBP 優於 RVP**（22% vs 36%）；**PVC 負荷 ≥10% 是動態 VT/VF 預警**（次 30 天 IRR 13.2）。
7. **結構介入併發症預警**：TAVR 冠狀動脈阻塞不只瓣葉蓋口（R-ACAOS 外壓、ViV-BVF 竇部封存）；PFO 關閉後新胸痛想到主動脈侵蝕；血管外 ICD 導線 CPR 後可移位；PFA 仍可能傷食道——**術後新症狀，早影像、早處理**。

---

<!-- _class: ref -->
# 📖 參考文獻 (1/2)

**NEJM / Lancet**
1. Stähli BE, et al. Timing of PCI in Patients Undergoing TAVI (TAVI-PCI). *N Engl J Med*. 2026;395(23):2319-2331. https://doi.org/10.1056/NEJMoa2606924 （PMID 42670987）
2. The Valve before the Stent — Sequencing Coronary Revascularization and TAVI (Editorial). *N Engl J Med*. 2026. https://pubmed.ncbi.nlm.nih.gov/43159655/
3. Gaudino M, et al. Coronary-Artery Bypass Grafting (Review). *N Engl J Med*. 2026;395(23):2344-2357. https://doi.org/10.1056/NEJMra2516382
4. Thurston AJF, et al. Global adoption of a new universal definition of MI (Comment). *Lancet*. 2026. https://doi.org/10.1016/S0140-6736(26)02414-1

**European Heart Journal**
5. Tweet MS, et al. SCAD: a novel risk score. *Eur Heart J*. 2026. https://doi.org/10.1093/eurheartj/ehag914
6. Atzema CL, et al. AF in the emergency room: validation of the AFTER tool. *Eur Heart J*. 2026. https://doi.org/10.1093/eurheartj/ehag763
7. Raffo C, et al. LAAC and oral anticoagulation in AF (Review). *Eur Heart J*. 2026. https://doi.org/10.1093/eurheartj/ehag925

**JACC Family**
8. Khera A, et al. 2026 ACC/AHA Primary Prevention Guideline. *J Am Coll Cardiol*. 2026;88(23S1):e3873-e3972. https://doi.org/10.1016/j.jacc.2026.08.038
9. Joseph L, et al. Age/Sex-Adjusted MFR Reference Values (REFINE PET). *J Am Coll Cardiol*. 2026;88(23):2516-2533. https://doi.org/10.1016/j.jacc.2026.09.1867
10. Tan ESJ, et al. Long-Term Outcomes of LBBP in Bradycardia. *JACC Clin Electrophysiol*. 2026. https://doi.org/10.1016/j.jacep.2026.11.007

---

<!-- _class: ref -->
# 📖 參考文獻 (2/2)

**JACC / Circulation Family**
11. Pothineni NVK, et al. PVC Burden and Incidence of VT/VF (ICM). *JACC Adv*. 2026;6(1 Pt 2):103597. https://doi.org/10.1016/j.jacadv.2026.103597
12. Dagan M, et al. STRATIFY-HFpEF Risk Score. *JACC Adv*. 2026;6(1 Pt 2):103609. https://doi.org/10.1016/j.jacadv.2026.103609
13. Khera A, et al. 2026 Primary Prevention Guideline. *Circulation*. 2026. https://doi.org/10.1161/CIR.0000000000001498
14. Kahn SR, et al. QoL in PTS After Iliac Vein Stent (C-TRACT). *Circulation*. 2026. https://doi.org/10.1161/CIRCULATIONAHA.126.083155
15. Hascoët S, et al. IE After TPVI (ENDOCPULM). *Circ Cardiovasc Interv*. 2026. https://doi.org/10.1161/CIRCINTERVENTIONS.125.016297
16. Mukherjee M, et al. Immune-Mediated Myocardial Inflammation (AHA Statement). *Circulation*. 2026. https://doi.org/10.1161/CIR.0000000000001487

**EuroIntervention / Case Reports**
17. Caminiti R, et al. Crystalline vs amorphous paclitaxel-coated balloons (meta-analysis). *EuroIntervention*. 2026;22(23):e1287-e1296. https://doi.org/10.4244/EIJ-D-26-00915
18. Yang S, et al. RCA Compression During TAVR in R-ACAOS. *JACC Case Rep*. 2026;31(49):111248. https://doi.org/10.1016/j.jaccas.2026.111248
19. Continisio S, et al. Sinus Sequestration After BVF in ViV-TAVI. *Catheter Cardiovasc Interv*. 2026. https://doi.org/10.1002/ccd.71077
20. Panday SR, et al. Transfemoral-Transseptal TMVR After Failed TEER. *JACC Case Rep*. 2026:111754. https://doi.org/10.1016/j.jaccas.2026.111754

---

<!-- _class: abbr -->
# 縮寫對照 (1/2)

| 縮寫 | 全稱 | 中文 |
|------|------|------|
| ASCVD | Atherosclerotic Cardiovascular Disease | 動脈硬化性心血管疾病 |
| PREVENT | Predicting Risk of CVD EVENTs equations | AHA 心血管事件風險方程式 |
| PCE | Pooled Cohort Equations | 彙整世代方程式 |
| CAC | Coronary Artery Calcium | 冠狀動脈鈣化分數 |
| TAVI/TAVR | Transcatheter Aortic Valve Implantation/Replacement | 經導管主動脈瓣置換 |
| PCI | Percutaneous Coronary Intervention | 經皮冠狀動脈介入 |
| AS / CAD | Aortic Stenosis / Coronary Artery Disease | 主動脈瓣狹窄／冠狀動脈疾病 |
| SCAD | Spontaneous Coronary Artery Dissection | 自發性冠狀動脈剝離 |
| AF | Atrial Fibrillation | 心房顫動 |
| AFTER | AF in The Emergency Room (tool) | 急診 AF 風險工具 |
| MFR / PET | Myocardial Flow Reserve / Positron Emission Tomography | 心肌血流儲備／正子斷層 |
| MACE | Major Adverse Cardiovascular Events | 重大不良心血管事件 |
| HR / RD / IRR | Hazard Ratio / Risk Difference / Incidence Rate Ratio | 風險比／風險差／發生率比 |

---

<!-- _class: abbr -->
# 縮寫對照 (2/2)

| 縮寫 | 全稱 | 中文 |
|------|------|------|
| TEER / M-TEER | (Mitral) Transcatheter Edge-to-Edge Repair | （二尖瓣）經導管緣對緣修補 |
| MR / TMVR | Mitral Regurgitation / Transcatheter MV Replacement | 二尖瓣逆流／經導管二尖瓣置換 |
| ViV / BVF | Valve-in-Valve / Bioprosthetic Valve Fracture | 瓣中瓣／生物瓣擴張破裂 |
| R-ACAOS | Right Anomalous Coronary Artery from Opposite Sinus | 右冠起源於對側竇 |
| IVUS | Intravascular Ultrasound | 血管內超音波 |
| LAVI / BI | Left Atrial Volume Index / Barthel Index | 左心房容積指數／巴氏量表 |
| PFO | Patent Foramen Ovale | 開放性卵圓孔 |
| ICD | Implantable Cardioverter-Defibrillator | 植入式去顫器 |
| PFA | Pulsed Field Ablation | 脈衝場燒灼 |
| LBBP / RVP | Left Bundle Branch Pacing / Right Ventricular Pacing | 左束支起搏／右心室起搏 |
| PVC / VT / VF | Premature Ventricular Contraction / Ventricular Tachycardia / Fibrillation | 心室早收／心室頻脈／顫動 |
| HFpEF | HF with preserved Ejection Fraction | 射血分數保留之心衰 |
| DCB / TLR / LLL | Drug-Coated Balloon / Target Lesion Revasc / Late Lumen Loss | 塗藥球囊／標的病灶再介入／晚期管腔流失 |
| PTS / TPVI / IE | Postthrombotic Syndrome / Transcatheter Pulmonary Valve Implantation / Infective Endocarditis | 血栓後症候群／經導管肺動脈瓣置換／感染性心內膜炎 |

---

<!-- _class: lead -->
# 謝謝聆聽
## Q & A

**讀書會共筆整理人：謝慕揚 MD, PhD, FESC**

2026-12-05 ~ 2026-12-11｜6 大固定欄目

> 本投影片為讀書會共筆之教學整理，僅供醫療專業人員教學與學術討論參考，不構成個別臨床決策建議。所有數據以原始文獻為準。
