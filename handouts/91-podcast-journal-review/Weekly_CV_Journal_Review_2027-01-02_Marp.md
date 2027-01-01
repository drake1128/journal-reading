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
  section.lead blockquote { color: #2d3436; }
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
  section.bignum h1 { color: #ffffff; font-size: 3.3em; border-bottom: none; }
  section.bignum h2 { color: #b0c4de; font-size: 1.3em; }
  section.bignum h3 { color: #ffe082; font-size: 1.15em; font-weight: normal; }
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
  section.small-text { font-size: 0.72em; }
  section.abbr { font-size: 0.60em; }
  .qr {
    position: absolute;
    right: 40px;
    bottom: 80px;
    text-align: center;
    font-size: 0.65em;
    color: #555;
  }
  .qr img { width: 110px; height: 110px; border: 1px solid #dcdde1; }
footer: '謝慕揚 MD, PhD, FESC | Weekly CV Journal Review | 2026-12-26 ~ 2027-01-02'
---

<!-- _class: lead -->
# 每週心血管期刊文獻回顧
## Weekly Cardiovascular Journal Review
### 2026-12-26 ~ 2027-01-02

**讀書會共筆整理人：謝慕揚 MD, PhD, FESC**

涵蓋期刊：NEJM｜Lancet｜EHJ｜JACC 系列｜Circulation 系列｜EuroIntervention

📱 每篇 Top Pick、TAVI、TEER 與 Case 皆附 QR Code，可掃描跳轉原文

---

# 🎯 本週主題與固定欄目

## 把訊號拆開來看 — 提早介入的邊界與大型陰性試驗的提醒

**本週六大固定欄目**：

1. ⭐ **Top 5 Picks** — PROGRESS、TRISCEND II 2 年、RACE-CARS、DCB 統合分析、POWDER-CIED
2. 🫀 **TAVI Section** — EXPAND TAVR II、2 萬人腦中風預測、術前 QFR 回顧
3. 🔧 **TEER Section** — T-TEER vs TTVR、EuroTR 合併 MR、OCEAN-Mitral 瓣葉鈣化
4. 📚 **Honorable Mentions** — TRIPLACE 血栓與壓差、DragonFly-T、OCEAN-LAAC、FBN2、PROSPECT II、心包膜炎
5. 🔬 **Case Reports** — 結構介入與導管室搶救實例 × 5
6. 📖 **Take Home Message + 參考文獻 + 縮寫對照**

---

# ⭐ Top 5 Picks

| 試驗／研究 | 期刊 | 關鍵數字 |
|-----------|------|----------|
| **PROGRESS**（中度 AS 提早 TAVR） | *N Engl J Med* | 2 年死亡或 HF **16.7% vs 23.9%**（p = 0.02）；全因死亡 8.4% vs 7.3% |
| **TRISCEND II 2 年**（EVOQUE TTVR） | *JACC Interv* | 94.9% ≤ 輕度 TR；**mITT 死亡／複合未達顯著**（63.9% 跨組） |
| **RACE-CARS**（社區＋EMS 心跳停止） | *N Engl J Med* | n = 22,459；出院良好神經學存活 **9.0% vs 9.4%**（OR 0.97，p = 0.80） |
| **DCB vs POBA / DES 統合分析** | *Circ Interv* | 39 RCT（n = 14,081）；vs POBA TLR RR **0.42**；vs DES TLR RR **1.37** |
| **POWDER-CIED**（多醣體止血粉） | *Circulation* | n = 1,039；≥ 2 級囊袋血腫 **5.2% vs 5.4%**（OR 0.98，p = 0.947） |

---

<!-- _class: divider -->
# Pick #1
## PROGRESS Trial
### 中度主動脈瓣狹窄合併高風險特徵之提早 TAVR

---

# PROGRESS — 設計

**Généreux P, Makkar RR, Pibarot P, et al.** *N Engl J Med* 2026;395(25):2501–2513.
🔗 [DOI: 10.1056/NEJMoa2607326](https://doi.org/10.1056/NEJMoa2607326)

- 國際 74 中心、開放標籤隨機對照試驗 (Randomized Controlled Trial, RCT)
- n = **744**（TAVR 373 vs 臨床追蹤 371）；均齡 78 歲、45.6% 低手術風險
- 對象：中度主動脈瓣狹窄 (Aortic Stenosis, AS；平均 AVA 1.2 cm²、Vmax 3.3 m/s) 併 ≥ 1 項高風險特徵
- 介入：經股動脈球囊擴張瓣 (Balloon-Expandable Valve, BEV) TAVR vs 臨床追蹤
- 主要終點（2 年）：全因死亡或心衰竭 (Heart Failure, HF) 事件（含住院或門診）

<div class="qr">
<img src="data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAMgAAADIAQMAAACXljzdAAAABlBMVEX///8AAABVwtN+AAAACXBIWXMAAA7EAAAOxAGVKw4bAAABlklEQVRYhdWYMbLDIAxE5aGg9BF8FN/McDQfxUegdOFB2ZVI5ufPpLZM4cS8FAhWKxGRn6Moh0huq+qVj1Unm+kByGYLnK7cxo90ujgVnCTVo/D7yrlF63TNqvUJBDvf1spTYGxPIZJORDTpufAUHkBcO3rOWj0L/6nqRlKGlpGNtadz2ct3nsYkY2DHd+nc8fLtcjEJ4znwOOedr4inp4ZnbMI9P6AU92s4SbUJzEQmG3Z+YX2hX19Z6Xx+CpEJxuxvXhV3ROincD/x2tcTXRk7rq4T+klkAlduS4XzyfA81pKhkLjElz/8mk7C2PTt3YEJ5uB58JBuHqIWVXjCT/NrYZX5aCcysdpY2W3A+ZSEzkf13082ZKAN8zfhqlODN0t00pB79BD1jYfzmUJCk9HhZ++VkY12CtpDkxEDXVu81jA9NTgxxfMeZV10/txLJDTZ/ngIFHRQNaP+3E/eNz2r2CMz3UPiE9OGdZ1UzcL/NB5APs6nYwQnph27A/ImyG4DEt9LbDKyEZ0d9cKKTd2vNTb5OV44pWe9G5zARAAAAABJRU5ErkJggg=="><br>📱 Scan DOI
</div>

---

<!-- _class: bignum -->
# 16.7% vs 23.9%
## 2 年全因死亡或心衰竭事件（風險差 −7.2 個百分點）
### p = 0.02（優越性）｜全因死亡 8.4% vs 7.3%

心衰竭事件：**10.8% vs 19.0%**（心衰竭住院 7.4% vs 14.9%）

---

# PROGRESS — 臨床啟示

> ⚠️ **把終點拆開來看**：2 年主要終點勝出**完全由心衰竭事件驅動**，全因死亡率兩組並無優勢（8.4% vs 7.3%）。

- 開放標籤設計下，非住院心衰竭事件較易受臨床評估偏差影響
- 同刊社論（Otto CM, *The P in PICOT*）提醒：**病人篩選（高風險特徵）**才是核心
- 尚未適用無症狀、無心室受損的一般中度 AS；靜待自膨瓣 **EXPAND TAVR II** 驗證

---

<!-- _class: divider -->
# Pick #2
## TRISCEND II（2 年結果）
### EVOQUE 經導管三尖瓣置換的中期考驗

---

# TRISCEND II 2 年 — 設計與結果

**Thourani VH, Kodali SK, Hahn RT, et al.** *JACC Cardiovasc Interv* 2026;19(24):3337–3350.
🔗 [DOI: 10.1016/j.jcin.2026.10.043](https://doi.org/10.1016/j.jcin.2026.10.043)

- n = **400**（2:1 隨機分派：EVOQUE TTVR + OMT 267 vs 單純 OMT 133）
- 對照組滿 1 年後允許跨組 → 高達 **63.9%** 選擇跨組接受 TTVR

| 分析指標（2 年） | 結果 |
|------------------|------|
| **mITT 全因死亡 / 複合終點** | **兩組無統計顯著差異** |
| **TR 消除與生活品質** | **94.9%** ≤ 輕度 TR；KCCQ-OS **+17.8 分** |
| **非隨機跨組比較（TTVR vs 未跨組）** | ACM 19.1% vs 44.9%（p < 0.001；**具存活偏差**） |

<div class="qr">
<img src="data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAMgAAADIAQMAAACXljzdAAAABlBMVEX///8AAABVwtN+AAAACXBIWXMAAA7EAAAOxAGVKw4bAAABj0lEQVRYhdWXsZWEMAxEx4/AISW4FDpbuzRKoQRCAh46jWTYu9u3MUKBl/UnQDAaycDXqMLAsOl12rmRbOcIQF7wf9sokva8TGIcwckgslToOlsms2alN7UnEOYz4xi2wqyeQoC8TiI7ykemMYlrZ88r6gEnf1R1I/FqJJka3/X8r05jknewDrOq+9Pp4hHms3BhPrZxDGshj0zUPVau7tdZFc1bqZ3QBBjpfOrXTasRU3PFIzSpqvXSTqfmTpL+fW4n6iEjq09duV6ZFGmxSWXHbu7Kia6sfFzc+UITmFOja1mrUdPzfMKSRAJTtFgdVrH5LjapO6sxvZ3vrZ3A5GXvnH4N2HwHZjX1OeRmgtznNz6pxbCqyyE20S5S9DfT+UwtianV4ASuYuisbGGNfLpOUzGJh+naZiQ9D5qBxyZ8fJ9HT/fwCR+hyfUVOI/KZr3cu0wAcp70tALFTtW/3SU46dORuGoKdfIA4s6nfmL5SHgC13K2/kLnO7Qa5xqb9GoUdkW6tuj5ldqJTb7GD5YtC+jSv7OEAAAAAElFTkSuQmCC"><br>📱 Scan DOI
</div>

---

# TRISCEND II 2 年 — 臨床啟示

> 💡 瓣膜持久度與症狀改善確實亮眼，但**正式修改版意向治療分析 (mITT) 並未證明降低 2 年死亡率**。

- 對照組必須先活過第 1 年才能跨組，使跨組分析帶有明顯存活偏差
- 事後敏感度分析雖提示存活趨勢，僅屬假說支持
- 須同步評估 TTVR 的出血、節律器與 **11.3% 瓣膜血栓風險**（見 TRIPLACE）

---

<!-- _class: divider -->
# Pick #3
## RACE-CARS Trial
### 社區與救護系統多面向介入治療院外心跳停止

---

# RACE-CARS — 設計與結果

**Malta Hansen C, Krychtiuk KA, Starks MA, et al.** *N Engl J Med* 2026;395(25):2514–2524.
🔗 [DOI: 10.1056/NEJMoa2612757](https://doi.org/10.1056/NEJMoa2612757)

- 美國北卡羅來納州 55 叢集登錄式叢集 RCT，共 **22,459 名**院外心跳停止 (OHCA) 成人
- 介入：911 派遣員辨識與線上指導 CPR＋社區 CPR 訓練＋強化第一線 AED 使用

| 主要終點（出院良好神經學存活 CPC 1–2） | 結果 |
|----------------------------------------|------|
| 介入組（n = 11,608） | **9.0%**（1,048 人） |
| 常規照護組（n = 10,839） | **9.4%**（1,017 人） |
| 校正勝算比 (OR) | **0.97**（95% CI 0.75–1.26；**p = 0.80**） |

<div class="qr">
<img src="data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAMgAAADIAQMAAACXljzdAAAABlBMVEX///8AAABVwtN+AAAACXBIWXMAAA7EAAAOxAGVKw4bAAABkUlEQVRYhdWYMbKDMAxExbhwyRE4im/28dE4CkegpPBYf1dymCQzqREuCPGjiOzVeonIz7Eqh0g+imrLe9HJZnoA8mc/cGr5GA/p1DgVnCTVfeV94dyidWqzan0CwcofpXIXWNtTiKQTFU16LtyFBxDXjp6zVu/CL1XdSNahZXRj7elctvWzT2OSMbDim3Su+PrpcjEJ69lxOeeNX1FPTweuDyDy8ms4SfWJHppQ8YsOv25Z6Xy+C5EJVbPbTVFX0KS+C/cT+Nshw5W7ZHWd0E9Ck7Gu5+vKs+RSSFTi2uD6UxuoB93IewlN0If4RB/CQ7p5CHvS/S8uce04YUb6VlVcsvBURJ9aPULnK55D7ibw4wVz1IkTSQe8WYITmZnWzPlswPlcIZFJskTEXWBWRjfaLmgPTV41WFZuXtX8luxikpFHR4rO13uJhCae/XG+0PkSDneo5u38uZf4m17zEztbDZe7RCdMG546zf/4n8YDyEidnPMRnJh2vJ6RNtCN2xqbXN0o1AtPbOq+1Njk5/gHFzs7jgmjJX0AAAAASUVORK5CYII="><br>📱 Scan DOI
</div>

---

# RACE-CARS — 臨床啟示

> ❌ **理念正確 ≠ 落地即能提升族群存活率**

- 4 年整體旁觀者 CPR 比例未拉開（44.8% vs 42.3%），僅最後一年出現上升訊號
- 社區受訓覆蓋率（約 4.8%）與對照組常規進步皆會稀釋區域層級介入效應
- 公共衛生計畫須長期追蹤真實覆蓋率與即時執行品質，而非一次性宣導

---

<!-- _class: divider -->
# Pick #4
## DCB vs POBA 或 DES
### 39 篇 RCT、14,081 人成對統合分析

---

# DCB 統合分析 — 設計與結果

**Madanchi M, Maiorano S, Bhatt DL, et al.** *Circ Cardiovasc Interv* 2026.
🔗 [DOI: 10.1161/CIRCINTERVENTIONS.126.017415](https://doi.org/10.1161/CIRCINTERVENTIONS.126.017415)

- 納入 **39 個 RCT、14,081 人**（15 篇 DCB vs POBA；26 篇 DCB vs DES），檢索至 2026 年 6 月

| 比較組別 | TLR Risk Ratio (95% CI) | MI Risk Ratio (95% CI) |
|----------|-------------------------|------------------------|
| **DCB vs POBA** | **0.42**（0.32–0.55）✅ | **0.61**（0.45–0.83）✅ |
| **DCB vs DES** | **1.37**（1.04–1.79）⚠️ | 0.86（0.68–1.09）➖ |

- **de novo 原發病灶與 ISR 次族群結果完全一致**；死亡與急性閉鎖無顯著差異

<div class="qr">
<img src="data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAMgAAADIAQMAAACXljzdAAAABlBMVEX///8AAABVwtN+AAAACXBIWXMAAA7EAAAOxAGVKw4bAAABi0lEQVRYhdWYMZLDIAxF5XFByRE4im8WOFqOwhFcuvBY+7+E49ndSW1ZBZPJSxHhxwcs8rWqsmTe+HFPfdHJvjkCkJf9wUm3rG3apahiRAUns2qvgvEtGNnPnlXbEwj7eddpT+DPISJpXWAMDHoGcXf2tAp5X9ofq24kvhpJlnbMW8GM/1qnMclVJGb3v4pH2E/ngH6Qf8iQY17RVXCCFdjF8lrYjzb+1NyJTNydkddJdRgvock0+nFrLPnUn8L9hBkCLUYqSzGvi7boxOeXGcJZJ8/dMzE0YVKb107cbglNKna90pjO3F9S5/mOuscmZnzljm1EL3ciEyTfWswd+kLjmXzYcQKQ14xk4/k4cxfZuBrnFR1IbCKWfMy86nmM5DNDYhNajPnPg9hGvnxuUzGJlyefGa3CBxKcnPu2+ina83okX1ziT4F5zdsfCfrp163gVuI3PZtrnIeKNTEyJDyxOx7LjDZPnkBUzzcYXsGJuXO+BUideZL1PI9GJWM1+tleP29fWmzytX4AI1NowuEVTyIAAAAASUVORK5CYII="><br>📱 Scan DOI
</div>

---

<!-- _class: bignum -->
# RR 1.37
## DCB vs DES 之目標病灶再血運重建 (TLR)
### 95% CI 1.04–1.79｜de novo 與 ISR 皆一致

但對比 POBA：TLR RR **0.42**、MI RR **0.61** — 球囊策略首選 DCB

---

<!-- _class: divider -->
# Pick #5
## POWDER-CIED Trial
### 多醣體止血粉能否減少 CIED 囊袋血腫？

---

# POWDER-CIED — 設計與結果

**Kadhim K, Puvrez A, Kakarla S, et al.** *Circulation* 2026.
🔗 [DOI: 10.1161/CIRCULATIONAHA.126.083631](https://doi.org/10.1161/CIRCULATIONAHA.126.083631)

- Phase 4 多中心雙盲 RCT，n = **1,039**（MPH 止血粉 518 vs 標準照護 521）
- 對象：接受心臟植入式電子裝置 (CIED) 植入手術成人（中位年齡 75 歲）

| 終點 | MPH 組 | 對照組 | 統計結果 |
|------|--------|--------|----------|
| **6 週內 ≥ 2 級囊袋血腫** | **5.2%** | **5.4%** | OR **0.98**（0.58–1.67；p = 0.947） |
| 術後 CRP / WBC | 7.1 mg/L / 8.3 | 5.6 mg/L / 7.8 | **p = 0.049 / p = 0.007** |
| 6 個月 CIED 感染 | 0.4% | 0.6% | p > 0.999 |

> ❌ **別再常規撒止血粉**：無減血腫效益、略拉高發炎指標、徒增耗材成本。

<div class="qr">
<img src="data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAMgAAADIAQMAAACXljzdAAAABlBMVEX///8AAABVwtN+AAAACXBIWXMAAA7EAAAOxAGVKw4bAAABj0lEQVRYhdWYMbKDMAxExbig9BE4CjeLfTSOwhEoKRj270rwZ/L/pI5Q4Un8UiBrtXIw+xgNCrNxm/twjOuMwXfOBOTlD8i9TatNAFdGclKAtenzbz5HBfoTCE9eVeDpL/YcYmVXSr4+goR2sFd0qAr9j6q+SKIbpeu5n2WflvbepznJFUXaoJP4+hYpifJZuex10UoPOcvGrHITRpWKWQUoKyqIP5V2MpMXO5BJyK+9CrgUb6kJfaOupm8zQjsDrip8neip7XZlTkDX9YSem2hP6x7TG/SQo7pCMpN2WPW5XeFz29rp6rbkZNwmdqPVJfyvQbpuuUloJ/yatfinqqyEbdl9Nsr5qBo53xz3kG8T+vEUU7pds7psvIFabuLOB89n8CkyqD1bdsIq+CzRyds1yGecqUnE7X/ak50gObnuo36Lvl27hvMlJnH3N3e+M/zEYsokIPFP7xDRBPS43SU9UTf67JNqJr3TeAJx57vvykhPXDtStN5djH7+FX4fTUzubkQ4n+Z2kXZyk4/xA20RPF0XgFJyAAAAAElFTkSuQmCC"><br>📱 Scan DOI
</div>

---

<!-- _class: divider -->
# 🫀 TAVI Section
## 本週 TAVI 相關文獻
### 結構性心臟病主動脈瓣焦點（另見 Pick #1 PROGRESS）

---

# TAVI #1 — EXPAND TAVR II 試驗設計

**Windecker S, Sorajja P, Cavalcante JL, et al.** *Struct Heart* 2027;11(2):101184.
🔗 [DOI: 10.1016/j.shj.2026.101184](https://doi.org/10.1016/j.shj.2026.101184)

- 自膨瓣（美敦力 Evolut PRO+ / FX / FX+）挑戰中度 AS 的大型國際 RCT（NCT05149755）
- 跨 16 國 96 中心共收納 **692 人**（≥ 65 歲、核心實驗室確認中度 AS 併 ≥ 1 項高風險特徵），依 LVEF（< 50% vs ≥ 50%）分層
- **2 年主要療效終點**：全因死亡、心衰竭事件、或因病情不穩須換瓣／再介入
- 規劃 **10 年長期追蹤** — 與 PROGRESS（BEV）互補，直接檢驗自膨瓣血流動力學優勢與長期耐久性

<div class="qr">
<img src="data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAMgAAADIAQMAAACXljzdAAAABlBMVEX///8AAABVwtN+AAAACXBIWXMAAA7EAAAOxAGVKw4bAAABlklEQVRYhdWXsZGEMAxF5SEgdAkuxZ1hl0YpLoGQgEGrL4m9u73ZGKGAYXgEWHx9SURfozGCaN5qZ97lQdInZwCy6AemY95wM4/K6cBdcDIxj4b72oXwSunIzP0JRDKPv3BQYX4OoQmqAfl30pjEtMN75n6RP6q6kVg1Qte1n9Ne1o86jUk8JONyEnmytg+bC0lwniGXPa90grdz2gp4ZII6LKIa+QssV1E0XoV2IhNy5xO/dv8zxVNoskx7HiQVSup8hOzbX7ifNOSX5ds39BKPwj02gXuUnjBnwPPgIUc27QQmDcQVrdpoqEk/aViiXQa1l9Ff5qF9kKDxyESj4TxXV7y0E5kspG6nzpeUw/mqThv3E8rD83uS5Focb9MJNDTB5GbOx1KTmJF4M+2EJmLPjKkTmZ+HNfLKZ2hi4YqGe8g+mH9NdjGJz6M6RSttNuFTaGKzv82jtm+jBH62gluJb3qYOgnOxm8PiU+0GrUPQjUFOnkAYd9PwdnUHZq4lt35CKrJulNFJu9q9Cka+yu0E5t8jRc1aQ5eDLog3gAAAABJRU5ErkJggg=="><br>📱 Scan DOI
</div>

---

# TAVI #2 — 機器學習預測 TAVR 後神經學事件（n = 20,740）

**Itelman E, Altman Y, Yacobi B, et al.** *Struct Heart* 2027;11(1):101139.
🔗 [DOI: 10.1016/j.shj.2026.101139](https://doi.org/10.1016/j.shj.2026.101139)

- 國際 16 中心登錄 **20,740 例 TAVR**；住院腦中風／TIA 共 **562 例（2.7%）**
- 以 37 項臨床、超音波與術式變項比較 CatBoost 與正規化邏輯迴歸
- 測試集判別力偏低：**邏輯迴歸 AUC 0.631**（0.575–0.690）vs **CatBoost AUC 0.600**（0.550–0.652）；時間驗證 0.654 vs 0.629；最高風險十分位發生率 6.8%
- **啟示**：單靠常規登錄資料連 ML 也難精準挑出會中風的個體 → 反映腦栓塞保護裝置 (CEPD) 精準選病之難題

<div class="qr">
<img src="data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAMgAAADIAQMAAACXljzdAAAABlBMVEX///8AAABVwtN+AAAACXBIWXMAAA7EAAAOxAGVKw4bAAABm0lEQVRYhdWYMZbDIAxExXPhkiNwFN/McLQcxUdw6cIP7YyEk93sSx2ZwiF8ioBH0igiH0dVDpF5X5rqgYVkKz0AWe0HpnPeOZm3RdPJWXAyqW6V86WB6EPSmVXbHQhunm/hlKJ6HyITVUPy76QxiWtHj6ztIn9U9UXi0UhdL61PR3m8xWlMMgZuHCfByqO+pbmQhOfZ8Dgy1shrn/ZCHpmsyBva/C3giTm3uqrikopv28jX3fKfK15CE8Rp3gQR+lxLer2FAASpGNrYWUvGKNpik4ozlOskzHy49zwUEplAG1WGuimZjpj088Ql6/iUzPoyb1YHhXtDE5ndbehVFV+qikuqZw+4DTpROjtmPtTJAGSdhquHTrrgrlENd3OgsYnS2zOHKJwSPRIXanCCPqqoe2U7jxXyxbqpuMRHYvdnTon9YP7l7GKS4UfNRdum6g5fQhP3/mKZz/ttK/HPruCrxDu9k0SY2fSVQ25AkPmUrpOqKdTJDYhlPnWuru7QxLWsVmUsJjui8fKjUckVjeMfDGH/Su3EJh/HDyeq/SCk3GIUAAAAAElFTkSuQmCC"><br>📱 Scan DOI
</div>

---

# TAVI #3 — TAVI 術前定量血流分數 (QFR) 系統性回顧

**Alyaydin E, Schlüter J, Bargon SP, et al.** *Struct Heart* 2027;11(1):101142.
🔗 [DOI: 10.1016/j.shj.2026.101142](https://doi.org/10.1016/j.shj.2026.101142)

- 整合 **11 篇研究**（8 篇原始＋3 篇次分析），評估免壓力導絲 QFR 在重度 AS 病人之冠狀動脈功能評估
- **優點**：術前 QFR 與 FFR 高度相關（**AUC 常 > 0.90**），一致性優於非充血指標，且具死亡率預測力
- **關鍵限制**：
  - 高達 **30%** 血管因攝影影像品質不足遭排除
  - AS 越嚴重（特別是 **AVA < 0.60 cm²**），QFR 準確度明顯下滑

<div class="qr">
<img src="data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAMgAAADIAQMAAACXljzdAAAABlBMVEX///8AAABVwtN+AAAACXBIWXMAAA7EAAAOxAGVKw4bAAABkElEQVRYhdWXsbHEIAxExThwSAkuhc4OSnMpLsGhAw/6uxL+8+/+XGyZ4IbjEYBZVovI11aVTWTeS1M9MJBspAcgL1tgOuednXkrmk72gpNJdavslwaiq6Qzq7YnEHx5nsIpi+pziExUDcm/ncYkrh09sraLvKnqRuK3kbourU/Hsn7c05hkNHxx7AQja/2wuZCE+9nwc2SMkdc+7Qt5ZIJ/+wIV4xR4FlA0p1I7oQncDvsxv+7mf654CU3qdUOlqNpY0ut8bienrdpc+Vfli7bYBM6XtzGQ6Hyo4RzooQmqSN7c/lwbuI3sS2wino4ks77Mm9VB8NjkRVL7SEfv2olM0GFVFHe+Veh8ZaSNmwlcWUYSwtop8Wm3BBqaQBtqLxLsRw9mJEx1hQQmk2ckVhHbjxXyoj008TZeUzaLG9TgxE3PMmizSdUTvoQmnv09j/p728tOj0Culx6I0Nn0j4dEJyMjza6ahTp5AFH638h36uoOTVzLTHZ0PqFqsr2pIpPrNsKvPUujTlI7scnX9gPgBChRVhuOXwAAAABJRU5ErkJggg=="><br>📱 Scan DOI
</div>

---

<!-- _class: divider -->
# 🔧 TEER Section
## 三尖瓣與二尖瓣緣對緣修補進展
### T-TEER vs TTVR × EuroTR × OCEAN-Mitral

---

# TEER #1 — T-TEER vs TTVR 因果推論比較（n = 782）

**Puri R, Scotti A, Tereshchenko LG, et al.** *JACC Cardiovasc Interv* 2026;19(24):3304–3316.
🔗 [DOI: 10.1016/j.jcin.2026.08.013](https://doi.org/10.1016/j.jcin.2026.08.013)

- 整合 TRIVALVE（T-TEER，n = 384）與 TRIPLACE（TTVR，n = 398），以逆機率加權 (IPW) 平衡 14 項共變項
- **TR 消除**：TTVR 中位殘餘 TR **0（0–1）** vs T-TEER **2（1–2）**
- **但存活代價浮現**：TTVR 具早期全因死亡懲罰（**ATE −81.3 天**，p = 0.002；ATET −79 天，p = 0.003）與整體 MACE 不利訊號（**ATE −70.7 天**，p = 0.001）
- **臨床意義**：把 TR 歸零不等於立刻活更久；解剖適合時，安全性高的 T-TEER 仍是首選（屬假說生成）

<div class="qr">
<img src="data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAMgAAADIAQMAAACXljzdAAAABlBMVEX///8AAABVwtN+AAAACXBIWXMAAA7EAAAOxAGVKw4bAAABi0lEQVRYhdWYMZaDMAxExaNwyRF8FG629tF8FB+BkoLnWY0Eu9nNS41QQYK/i8iMRiIiH6OAIfOu36eDC5OtjADkS/xuX1CnI/UVxiU4mYFeRK/NMmma1QLUJxDm00SfRQaeQ0TSZuef3zKNSVw7R9qkDHHyR1U3Eq9GkrUOPev2r05jkt/gWSdV97vTxSPMp/PCfGxhzFsmj0zoHl0A9+ukiuZWaicyKbxjl1G/hmp9ra54CU38E6dT2wr8KdxP5MWVr98rGTU2McdQ98DlyuqCiykkNDm8Aqnrqxq5V0ITO3RVNP16Yh0W2N7oJJnz7VqHcoWrKjCx3lg5bYipv7FmO737fqKT0GbTxo8qZN4sg9BEM8lco4d4R9GtVEhoonWYoVrmrMywRr7ybSow8aCT+Iyk3VB0Vg5OTPH+3ne6h0/4Epr47M+L5oPderl3mQDk7NucOmFv1S8eEp2c0xFcNZk6eQTRqZP/vlg+CE/EtUwP8Tl/6KZWYpOzGsGuyB5uU15fa2zyMb4Bht76z9GvWrsAAAAASUVORK5CYII="><br>📱 Scan DOI
</div>

---

# TEER #2 — EuroTR：合併二尖瓣逆流對 T-TEER 的影響

**Felbel D, Stolz L, Gröger M, et al.** *JACC Cardiovasc Interv* 2026;19(24):3375–3386.
🔗 [DOI: 10.1016/j.jcin.2026.08.040](https://doi.org/10.1016/j.jcin.2026.08.040)

- 歐洲 EuroTR 登錄 **2,210 名** T-TEER 病人（2,067 人有基線 MR 分級），中位追蹤 355 天

| 基線 MR 分級 | 術後殘餘 TR ≥ 2+ | 2 年存活率 | 2 年死亡校正 HR |
|-------------|-----------------|------------|----------------|
| **0 / 1+**（n = 1,502） | 53.8% | **71.9%** | Reference |
| **2+**（n = 508） | 60.8% | **65.9%** | **1.45**（1.01–2.08，p = 0.047） |
| **3+ / 4+**（n = 57） | 69.2%（p = 0.004） | **61.9%**（p = 0.005） | **2.23**（1.01–4.88，p = 0.046） |

- **啟示**：做 T-TEER 前務必完整評估左心 MR，合併中度以上 MR 會顯著拉低修補與存活成效

<div class="qr">
<img src="data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAMgAAADIAQMAAACXljzdAAAABlBMVEX///8AAABVwtN+AAAACXBIWXMAAA7EAAAOxAGVKw4bAAABiklEQVRYhdWYPZbDIAyE5Ufh0kfwUbhZ4Gg+CkdwmcLPyowEm93NS21ZhX/4UlgwGkREvkZRhqQnnqeDA5ONnAHIQ/ztuWidjrllNS7BSVJtRXDdLJMNWS2q9Q6E+WyCtVhV70NE5t3mf/3INCZx7RzzLuUUJ39UdSHxaiTJ9cRcb//qNCZ5B+d6hro/nS4eYT6NF+ZjA2faV/LIBBW4NBl+PUPR/Cm1E5kUuAedj36t0HqurniJTew+nNqf+/pcTvi2KupwQR3278VAjU3gfFDI+XZl8KV1TwxLiudjaYxqxJJUCU0eYhVoirY6LGr9XXTidxIZMbQTlyTdrU5xtf5OmFX2PuRqAl1zn6a/9W9Ou2UQmoy9BF0nek8x53OFxCYQBAbYK5tabBV4mgpMPJiJ90g4D9qyxCa9H+X8d/fwDl9Ck+4hqNZMbnv5z/5zNeknPXadaqfqX+5yA+KdkqlmpU7uQMz5EtXtEZyYdvy/ADXnO1GNW4lNejXy9IdRdh7okVquscnXeAF61tqam0lQtQAAAABJRU5ErkJggg=="><br>📱 Scan DOI
</div>

---

# TEER #3 — OCEAN-Mitral：二尖瓣葉鈣化對 M-TEER 的影響

**Nishiura N, Kubo S, Ono S, et al.** *Int J Cardiol* 2026.
🔗 [DOI: 10.1016/j.ijcard.2026.135203](https://doi.org/10.1016/j.ijcard.2026.135203)

- 日本 OCEAN-Mitral 多中心登錄 **3,503 名** M-TEER 病人；188 人（**5.4%**）於 TEE 夾合區見二尖瓣葉鈣化 (MLC)
- MLC 組瓣口面積較小（4.4 vs 5.0 cm²）、合併 MAC 高達 **54.3% vs 13.6%**（p < 0.01）
- **關鍵對比**：
  - 術後殘餘 MR ≤ 1+ 或 ≤ 2+ 比例**兩組無差異**（p = 0.67 / 0.30）
  - 但 2 年死亡／HFH／再介入複合終點**校正 HR 1.34**（95% CI 1.05–1.71，**p = 0.02**），合併 MAC 趨勢更強（p interaction = 0.052）
- **啟示**：夾合區鈣化「夾得住 ≠ 中期預後一樣好」

<div class="qr">
<img src="data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAMgAAADIAQMAAACXljzdAAAABlBMVEX///8AAABVwtN+AAAACXBIWXMAAA7EAAAOxAGVKw4bAAABhklEQVRYhdWXva3DMAyEaahw6RE8ijaLNJpH0QguXQhm7kj/4L0gdWgWQqIvDcPjkRL5GkUZkjZ8HDovBrvZA5CX+Ldt0jr0sWU1LsFJUm1FcC7IZ9RFhj6p1icQ5sM7mVWfQ0TGNauCfGQak7h2+rhSL07+qOqHxLuRJNc9bfPyr09jkjtyhU6Q26fTxSPMp/FAPsIqlD2tOIMTVw39WugkWvlT005ggphsyvD0WvSrMGHJi3fMAU6t1I4M6lUIQhB05StmrfFJg0Koa84SzkFc2NwOTKCQVlzXviPtpm4JTUoX084mWa0PixoPTuB5MyY2p4yeHWraCU74n0M7rMJo3aoNczIAMV0bvmZ1WiWf3RiXiE0Obp2n85lCghM4H7rRnA9VKFYF3UMTD9/sfKezkRicuGxwt57O5xu+hCa++/PIx6ubBn6/Cn5K/KXnG77x20PCE/uvqWtTzUydPIDAqdX2zewmGJ2Ia/lwPrxcd3Sj7aOBydGNtnOgClRNonZik6/xBmunJuXkER/UAAAAAElFTkSuQmCC"><br>📱 Scan DOI
</div>

---

<!-- _class: divider -->
# 📚 Honorable Mentions
## 其他值得一讀

---

# 其他值得一讀（1/2）

| 研究 | 期刊 | 重點與關鍵數字 | DOI / PMID |
|------|------|---------------|-----------|
| **TRIPLACE 瓣膜血栓 & 出院壓差** | *JACC Interv* 2026 | 血栓 **11.3%**（中位 49 天，73.1% 亞臨床；強化抗凝降壓差 4.2→2.9 mmHg）；姊妹篇 dTVG **≥ 3.5 mmHg** 預測 3 年死亡（aHR **1.84**） | [血栓 DOI](https://doi.org/10.1016/j.jcin.2026.10.040)｜[壓差 DOI](https://doi.org/10.1016/j.jcin.2026.10.010) |
| **DragonFly-T 1 年結果** | *EuroIntervention* 2026 | n = 52；植入成功 **96.2%**、30 天 0 MAE、12 個月 MAE **5.8%**、69.3% ≤ 中度 TR、KCCQ **+31.8 分** | [DOI](https://doi.org/10.4244/EIJ-D-26-00786)｜[PMID 43245218](https://pubmed.ncbi.nlm.nih.gov/43245218/) |
| **OCEAN-LAAC 風險分層** | *EuroIntervention* 2026 | n = 2,031；82.4% 屬 CLOSURE-AF 高風險表型（aHR 1.36）；4 分臨床評分（貧血／低白蛋白／衰弱／失能）≥ 2 分者 **HR 2.07** | [DOI](https://doi.org/10.4244/EIJ-D-26-00807)｜[PMID 43245217](https://pubmed.ncbi.nlm.nih.gov/43245217/) |

---

# 其他值得一讀（2/2）

| 研究 | 期刊 | 重點與關鍵數字 | DOI / PMID |
|------|------|---------------|-----------|
| **FBN2 罕見變異與 BAV** | *Circulation* 2026 | 1,030 例 BAV＋37 萬 UK Biobank：**2.1%** BAV 攜帶 FBN2 變異（超過過去所有單基因總和），伴短指症但未增主動脈病變 | [DOI](https://doi.org/10.1161/CIRCULATIONAHA.126.080610)｜[PMID 43252438](https://pubmed.ncbi.nlm.nih.gov/43252438/) |
| **PROSPECT II 吸菸者斑塊** | *Circ Interv* 2026 | n = 886 三血管 NIRS-IVUS：吸菸者較年輕且多 STEMI，**但校正後非犯罪血管雙特徵易損斑塊盛行率與非吸菸者無差異** | [DOI](https://doi.org/10.1161/CIRCINTERVENTIONS.126.017319)｜[PMID 43254816](https://pubmed.ncbi.nlm.nih.gov/43254816/) |
| **NEJM 臨床綜述：心包膜炎** | *N Engl J Med* 2026 | 多模態影像（Echo／CMR／CT）診斷架構；歐美共識正式將**抗 IL-1 製劑**推升為第二線（美）或第三線（歐） | [DOI](https://doi.org/10.1056/NEJMra2604654)｜[PMID 43258103](https://pubmed.ncbi.nlm.nih.gov/43258103/) |

---

<!-- _class: divider -->
# 🔬 Case Reports
## 結構介入與導管室搶救實例
### 本週精選 × 5 例

---

# Case #1 — 4D ICE 導引清醒 T-TEER 併雙腔無導線節律器

**Pastormerlo LE, Mariani M, Benedetti G, et al.** *Catheter Cardiovasc Interv* 2026.
🔗 [DOI: 10.1002/ccd.71129](https://doi.org/10.1002/ccd.71129) ｜ [PMID 43252963](https://pubmed.ncbi.nlm.nih.gov/43252963/)

- 曾行外科主動脈瓣置換 (SAVR)＋病竇症候群＋重度 TR
- 術前策略：先植入**雙腔無導線節律器**，完全避免經三尖瓣導線干擾
- 術中亮點：因生物瓣聲影遮蔽 TEE 中隔瓣葉視角，改採 **4D ICE＋CT／透視融合影像**，在**清醒鎮靜免插管**下完成 T-TEER

> 💡 同時示範「無導線節律器避開 lead-TR」與「4D ICE 突破 TEE 聲影＋極簡麻醉」兩大實戰技巧。

<div class="qr">
<img src="data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAMgAAADIAQMAAACXljzdAAAABlBMVEX///8AAABVwtN+AAAACXBIWXMAAA7EAAAOxAGVKw4bAAABh0lEQVRYhdWXMa6EMAxEjVKk5AgchZstHI2jcISUFKv4z9gG6SNtjXGBQh4FScZjR+RnLMoQqW1W/XJisJmegHzsB4dvbfbRzjGnkpOC14XjWcF1k+E7qq5vINj5Nq84helNRMqBFQ16vIW4dvQYdcXIyD9VPUg8G6nree0Ff33L05wkAju+iZObzaUkZhx4HOOGtwoP6aUZz0wQUI2dAvy6QtHmf9LTEzqf+TW0Pq+ueMlOIujXlqfabtp6isDfGlXhrlx3+2iin2Qm9OMp9tcqIOr2uJtCkhOsR6joGMNPzvWkJdQ1ax88xOr24v1dbsL9n7SbXw/mHqd2MpOPOR/qC/KUZ4FVgc/ebTxNTBViOanubKXB5SQ34dZGLYleGR9RIalJOaKWnD2SnYL21MQD2SihaKWYNDm5+tHT7Rbv8CU18d7f+1F3PrPC61bwKImbHl2Z3YYtIjwkP0G3Qb1MGk95CZHIQ4/kxLWsrDK8/eFOhWzcltzkykY6n1SqplA7ucnP+ANIwwCM2p8YzgAAAABJRU5ErkJggg=="><br>📱 Scan DOI
</div>

---

# Case #2 — 緊急二葉瓣 TAVI：VA-ECMO 下靠 ECMELLA 才 ROSC

**Simone T, Cattaneo G, Testa L, et al.** *Am J Cardiol* 2027;282:55–59.
🔗 [DOI: 10.1016/j.amjcard.2026.10.021](https://doi.org/10.1016/j.amjcard.2026.10.021) ｜ [PMID 42918562](https://pubmed.ncbi.nlm.nih.gov/42918562/)

- 74M，混合二葉瓣病變（重度 AS＋AR）、LVEF 26%、66° 水平主動脈、乳酸 12 mmol/L
- 緊急 TAVI 卡弓→VF 轉 PEA→裝上周邊 VA-ECMO 並成功放完 29 mm 自膨瓣，但 **PEA 仍持續**
- **轉折**：純透視下逆行跨新瓣膜置入微軸幫浦建立 **ECMELLA 左心室減壓**，才立刻 ROSC（2 天後仍因既有器官衰竭過世）

> 💡 極差左心室＋VA-ECMO 後負荷＋瓣膜瞬間補緊＝LV 打不開 → 須提早規劃左心室減壓！

<div class="qr">
<img src="data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAMgAAADIAQMAAACXljzdAAAABlBMVEX///8AAABVwtN+AAAACXBIWXMAAA7EAAAOxAGVKw4bAAABoUlEQVRYhdWYMZaDMAxExaOg9BE4CjcLHI2j+AguKfyszEj2ZrP7UqO44AV+CoTGowGRj2tXLpGlbMdUeWGyKy0AedgNTnUp/LHkTY1LcDKr5p2/UQ/qOGWqSfX4BoJr6ALwqvo9ROYLvcBx/VdpTOLa0Sup1UPypqobie9G6no7Gu/6zz6NSfrCE+c1e+LvKyRhPRmHK504W8DbXFBVbELtrFAxuqBaFyiafx2qikp2VJJ3EhGt5n91dCEwsRqob/o1tCOT9v7cTqDoQmfT8rpfePMRm9DzsrTZKqlCD6nJFBKZYCMWjL0qiUmJwmjwE9YTm7Aed4+J+3BXy3exCeYLnQ/1nPIzWVw7gcne9+Ylm83EU+h8mJMByAOKXrs21HfjXIRZLjhBOrLUqT2/wVSokNjEszK6wDkIdVsXtIUmvoZTY+KgI+lXsotJRh7F6eHu4QlfQhPP/lBNomrofKgnv94KbiVDIfZeslgNw0PCE0tuNvuompU6+QJiHmKp0yuKTkT6d5dNPY82SHy8l0QlfTfaFwzP0uhF3o7Y5ON6AiyrJRipxLhnAAAAAElFTkSuQmCC"><br>📱 Scan DOI
</div>

---

# Case #3 — 斷裂冠脈導管階梯式取回與腦部防護

**Malavipathirana CTW, Senanayake S, Liyana NPP, et al.** *Eur Heart J Case Rep* 2027;11(1):ytag904.
🔗 [DOI: 10.1093/ehjcr/ytag904](https://doi.org/10.1093/ehjcr/ytag904) ｜ [PMID 43261490](https://pubmed.ncbi.nlm.nih.gov/43261490/)

- 68M NSTEMI 經橈動脈造影，Williams Right 導管遠端斷裂，交換導絲仍留於斷管內
- 球囊夾取與股動脈套索 (snare) 均失敗
- **關鍵策略**：刻意先將斷端從升主動脈**拉至降胸主動脈以護腦**，再以**三導絲纏繞＋球囊穩定**經 7 Fr 股鞘完整取回，1 個月神經與腎功能完好

> 💡 導管室 bailout 鐵則：**死守導絲、先移離主動脈弓護腦、再階梯升級取物**。

<div class="qr">
<img src="data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAMgAAADIAQMAAACXljzdAAAABlBMVEX///8AAABVwtN+AAAACXBIWXMAAA7EAAAOxAGVKw4bAAABkUlEQVRYhdWXvbGEMAyExRAQUoJLcWfg0ijFJRA6YNDblcy8Y24uRijg73Ng4fVKFvkZqzJEpj2X4eCHwb6cAchiExyOacegY6oixiU4GVXryuesgucNo2bV8gaCP++rkLS8h8jYXMzpK9OYxLWjbUYm2iyfm6oeJL4bqetczrFx1rd9GpP0oKJ5rbLKPUIS5lNxafMG95iwG89xR1axyQKnTsVWwTxEC4e6qiITmakU+jX10muNSGjCHKroQb+m1rEW6qsQguxJ3ZUxd6pb6M2xCbVMD/aYvAKaQiKTVZtYn6HdqbEbqW6JTfCWimUi2keRxybUDu7u16zbN1VFJcvotRyKV64Fs9KarQ95nniVvvyNeexwOYlN+A1u16xXZhcH5zOFhCZ4S5ZPdiexQp71DE08rqoHJ1EricHJ1Y+Kd9F2Hpy7J8Yl3vtDNejsvItGPvX/VPAo8ZMeZr3xX0Mbnx4SnbDrPLufQOgqLyFWsT0fDU9MO15leHKFgiBxP5fEJddupPNZL10sqxKb/Iw/+PImOoYpRTcAAAAASUVORK5CYII="><br>📱 Scan DOI
</div>

---

# Case #4 — 覆膜支架搶救 7 次頑固右冠脈支架內再狹窄

**Gersch S, Pfeffer S, Schmidt C, et al.** *Eur Heart J Case Rep* 2027;11(1):ytag868.
🔗 [DOI: 10.1093/ehjcr/ytag868](https://doi.org/10.1093/ehjcr/ytag868) ｜ [PMID 43256365](https://pubmed.ncbi.nlm.nih.gov/43256365/)

- 多重血管 CAD 男性，2019–2023 年近端 RCA 反覆再狹窄，歷經 **7 次** DES 與 DCB 仍復發
- 光學同調斷層掃描 (OCT) 確認為頑固的新生內膜過度增生
- 最終以**覆膜支架 (covered stent)** 形成物理屏障阻隔內膜長入，取得良好短中期管腔維持

> 💡 覆膜支架除處理穿孔外，在 OCT 證實為極端頑固內膜增生時可作為最後防線（須注意抗栓保護）。

<div class="qr">
<img src="data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAMgAAADIAQMAAACXljzdAAAABlBMVEX///8AAABVwtN+AAAACXBIWXMAAA7EAAAOxAGVKw4bAAABmElEQVRYhdWXsZGEMAxF5SFw6BIoxZ0dLm1LoQSHBAz/9CXDzt7NxggH4OERIPz1JYl8XQu4RHKvLWHTB8meHAHIj31g2nOX5ZC8iqSdj4KTCVgX7ms7dP/StwrQnkD0z/MUdpnRnkNkUtXw/8//Io1JXDvYCqh4i+dDVTcSz0bqmgrZ+NUfeRqTjEVF87rK8sfmQhLGs+plKy9VSNZsPKauUcUmph2xUwCjQuOrl6qCEs3D4lWGfk3/c8VLaGIeYrsKal3PAuMUAhDWaq0izEbJVLfQm2MTVUWf2+kY2SvgUEhckuB1O2M4NWMD44lMPB69q4fAOjsYj03U9PoM5qSr5q2dyESdj7XcnA/0a+GxVO82bid0Nuynv/Hvd3U5CU/mRlWwllgXh24KCU1UG951VncSK+SV01Rg4sumPzEnAcWE4OTsR8W7aJsHC0aehiXe+7uHeBet8azvqeBWMiY997es2rg85AFEuw1Y7aNqZurkCWR0Sh4PwhPTTtq9H1XtqGoKrrkkKDmzkZOruXazqFps8nX9AjF2+nRK+VkDAAAAAElFTkSuQmCC"><br>📱 Scan DOI
</div>

---

# Case #5 — 甲狀腺毒症偽裝左主幹 ACS：IVUS 免除白放支架

**Lee ZM, Phang KK, Foo JH, et al.** *Eur Heart J Case Rep* 2027;11(1):ytag894.
🔗 [DOI: 10.1093/ehjcr/ytag894](https://doi.org/10.1093/ehjcr/ytag894) ｜ [PMID 43261527](https://pubmed.ncbi.nlm.nih.gov/43261527/)

- 50F 未治療甲狀腺亢進＋抽菸，胸痛 7 小時、aVR ST 上升併廣泛 ST 下降、troponin I 1,300 pg/mL
- 造影見左主幹開口 70–80% 狹窄，給 200 μg 冠脈內硝化甘油僅**部分改善**
- **關鍵一步**：拉開指引导管補做 **IVUS**，證實動脈硬化斑塊極微 → 確診短暫血管痙攣，免除不必要的左主幹支架！

> 💡 開口部狹窄對 NTG 只部分緩解時，**拉開導管補一支 IVUS**，救病人一輩子免背支架。

<div class="qr">
<img src="data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAMgAAADIAQMAAACXljzdAAAABlBMVEX///8AAABVwtN+AAAACXBIWXMAAA7EAAAOxAGVKw4bAAABl0lEQVRYhdWXQY7DIAxFXbFgyRE4CjdrcrQepUfIkkWE53+btNMZdR0HKRHhsYjh+2NEvrZF2UTy1lYfuNnICEDu/rXnzSY9RW47h4KThM+F/aaC/gOziup6BYKVxy4gkqrrdYikLrb+9V+kMclUeS+IRLvF86GqE4lnI3Xd1pE6//ojT2OS2ahovp+y/LG5kMSMA69eHlBIRjaOtCGq2ISKrlAxdsE8RFf3vxGbiBTEY37NrzYVL6HJzNCdfk2tYy/Ud+F8ck+9HK6MFae6hd4cm3CtzfOsm/0EfCkkLElYdB2maNPG4n2JTZCHlWPwEGVU0Dh5bMIYPB5XzVs7kQlP9Eq3g/Mp/VrofG1WG6cTFD7MRvc3amaT5n8dmJhCoA2eJVbFYRIVEpokiyS588k8yJuO0MTbcepl5X2w/KrsYpJZjx5VtN0HizlfZOK1Px44n1fRLD/et4JTybzpserEWkMbLw+5AKHz2dlH1VTq5ALEq86kHo+GJ6Yddz7eXKEgZKPVo4HJkY10PtYZvL9SO7HJ1/YDEE4xzglcD2AAAAAASUVORK5CYII="><br>📱 Scan DOI
</div>

---

<!-- _class: lead -->
# 💎 Take Home Message

### 1. **PROGRESS（中度 AS）**：2 年死亡或 HF 降 7.2%（p = 0.02），但全因死亡無差異，僅限高風險特徵者
### 2. **TRISCEND II 2 年**：94.9% ≤ 輕度 TR、KCCQ +17.8，但 mITT 死亡率未達顯著；留意 TRIPLACE 11.3% 血栓與 dTVG ≥ 3.5 mmHg
### 3. **T-TEER vs TTVR**：因果推論提示 TTVR 具早期死亡代價，解剖適合仍首選 T-TEER；合併 MR 顯著惡化預後（EuroTR）
### 4. **OCEAN-Mitral**：M-TEER 遇夾合區鈣化「夾得住 ≠ 預後一樣好」（2 年複合 aHR 1.34）
### 5. **DCB 統合分析（39 RCT）**：完勝 POBA（TLR RR 0.42），但對比 DES **TLR 高 37%（RR 1.37）**
### 6. **大型陰性試驗提醒**：RACE-CARS（n = 22,459）與 POWDER-CIED（n = 1,039）皆陰性，直覺仍須實證
### 7. **TAVI 評估與導管室搶救**：ML 難精準預測 TAVR 中風（AUC 0.63）、QFR 在 AVA < 0.60 cm² 失準；極端休克善用 ECMELLA、疑似 LM 痙攣補 IVUS

---

<!-- _class: small-text -->
# 完整參考文獻 (1/2)

**Top 5 Picks**：
1. Généreux P, et al. PROGRESS Trial. [*N Engl J Med* 2026;395(25):2501–2513.](https://doi.org/10.1056/NEJMoa2607326)（PMID 42970708）
2. Otto CM. Moderate AS — The P in PICOT. [*N Engl J Med* 2026;395(25):2581–2582.](https://doi.org/10.1056/NEJMe2613400)（PMID 42970704）
3. Thourani VH, et al. TRISCEND II 2-Year Outcomes. [*JACC Cardiovasc Interv* 2026;19(24):3337–3350.](https://doi.org/10.1016/j.jcin.2026.10.043)（PMID 43251119）
4. Malta Hansen C, et al. RACE-CARS Trial. [*N Engl J Med* 2026;395(25):2514–2524.](https://doi.org/10.1056/NEJMoa2612757)（PMID 43001758）
5. Madanchi M, et al. DCB vs POBA or DES Meta-Analysis. [*Circ Cardiovasc Interv* 2026.](https://doi.org/10.1161/CIRCINTERVENTIONS.126.017415)（PMID 43259607）
6. Kadhim K, et al. POWDER-CIED RCT. [*Circulation* 2026.](https://doi.org/10.1161/CIRCULATIONAHA.126.083631)（PMID 43252410）

**TAVI Section**：
7. Windecker S, et al. EXPAND TAVR II Design. [*Struct Heart* 2027;11(2):101184.](https://doi.org/10.1016/j.shj.2026.101184)（PMID 43265058）
8. Itelman E, et al. ML Prediction of Neurologic Events After TAVR. [*Struct Heart* 2027;11(1):101139.](https://doi.org/10.1016/j.shj.2026.101139)（PMID 43248930）
9. Alyaydin E, et al. QFR for CAD in TAVI Systematic Review. [*Struct Heart* 2027;11(1):101142.](https://doi.org/10.1016/j.shj.2026.101142)（PMID 43202136）

---

<!-- _class: small-text -->
# 完整參考文獻 (2/2)

**TEER Section**：
10. Puri R, et al. T-TEER vs TTVR (TRIVALVE/TRIPLACE). [*JACC Cardiovasc Interv* 2026;19(24):3304–3316.](https://doi.org/10.1016/j.jcin.2026.08.013)（PMID 43070860）
11. Felbel D, et al. Concomitant MR in T-TEER (EuroTR). [*JACC Cardiovasc Interv* 2026;19(24):3375–3386.](https://doi.org/10.1016/j.jcin.2026.08.040)（PMID 43251122）
12. Nishiura N, et al. Mitral Leaflet Calcification in M-TEER (OCEAN-Mitral). [*Int J Cardiol* 2026.](https://doi.org/10.1016/j.ijcard.2026.135203)（PMID 43258665）

**Honorable Mentions**：
13. Echarte-Morales J, et al. TRIPLACE Valve Thrombosis. [*JACC Cardiovasc Interv* 2026;19(24):3320–3333.](https://doi.org/10.1016/j.jcin.2026.10.040)｜Biroli M, et al. dTVG. [*JACC Cardiovasc Interv* 2026;19(24):3354–3371.](https://doi.org/10.1016/j.jcin.2026.10.010)
14. Ren K, et al. DragonFly-T 1-Year. [*EuroIntervention* 2026;22(24):e1339–e1348.](https://doi.org/10.4244/EIJ-D-26-00786)｜Kobari Y, et al. OCEAN-LAAC. [*EuroIntervention* 2026;22(24):e1349–e1360.](https://doi.org/10.4244/EIJ-D-26-00807)
15. Koebbe LL, et al. FBN2 & BAV. [*Circulation* 2026.](https://doi.org/10.1161/CIRCULATIONAHA.126.080610)｜Dahlgren A, et al. PROSPECT II Smokers. [*Circ Cardiovasc Interv* 2026.](https://doi.org/10.1161/CIRCINTERVENTIONS.126.017319)
16. Wang TKM, et al. Pericarditis. [*N Engl J Med* 2026;395(25):2554–2569.](https://doi.org/10.1056/NEJMra2604654)

**Case Reports**：
17. Pastormerlo LE, et al. 4D ICE T-TEER. [*Catheter Cardiovasc Interv* 2026.](https://doi.org/10.1002/ccd.71129)｜Simone T, et al. Emergency TAVI ECMELLA. [*Am J Cardiol* 2027;282:55–59.](https://doi.org/10.1016/j.amjcard.2026.10.021)
18. Malavipathirana CTW, et al. Catheter Retrieval. [*Eur Heart J Case Rep* 2027;11(1):ytag904.](https://doi.org/10.1093/ehjcr/ytag904)｜Gersch S, et al. Covered Stent ISR. [*Eur Heart J Case Rep* 2027;11(1):ytag868.](https://doi.org/10.1093/ehjcr/ytag868)
19. Lee ZM, et al. Thyrotoxicosis LM Vasospasm. [*Eur Heart J Case Rep* 2027;11(1):ytag894.](https://doi.org/10.1093/ehjcr/ytag894)

---

<!-- _class: abbr -->
# 縮寫對照表 (1/2)

| 縮寫 | 全名 (English) | 中文 |
|------|---------------|------|
| ACM | All-Cause Mortality | 全因死亡率 |
| ACS | Acute Coronary Syndrome | 急性冠心症 |
| AED | Automated External Defibrillator | 自動體外心臟去顫器 |
| AS | Aortic Stenosis | 主動脈瓣狹窄 |
| ATE / ATET | Average Treatment Effect / on the Treated | 平均治療效應／受治者平均效應 |
| AUC | Area Under the ROC Curve | ROC 曲線下面積 |
| AVA | Aortic Valve Area | 主動脈瓣口面積 |
| BAV | Bicuspid Aortic Valve | 二葉主動脈瓣 |
| BEV / SEV | Balloon-Expandable / Self-Expanding Valve | 球囊擴張瓣／自膨瓣 |
| CAD | Coronary Artery Disease | 冠狀動脈疾病 |
| CEPD | Cerebral Embolic Protection Device | 腦栓塞保護裝置 |
| CIED | Cardiac Implantable Electronic Device | 心臟植入式電子裝置 |
| CPC | Cerebral Performance Category | 腦部功能分類 |
| CPR | Cardiopulmonary Resuscitation | 心肺復甦術 |
| DCB / DES / POBA | Drug-Coated Balloon / Drug-Eluting Stent / Plain Old Balloon Angioplasty | 塗藥球囊／塗藥支架／一般球囊 |
| dTVG | Discharge Transprosthetic Tricuspid Gradient | 出院跨人工三尖瓣壓差 |
| EMS | Emergency Medical Services | 緊急醫療救護系統 |
| FFR / QFR | Fractional / Quantitative Flow Ratio | 血流儲備分數／定量血流分數 |

---

<!-- _class: abbr -->
# 縮寫對照表 (2/2)

| 縮寫 | 全名 (English) | 中文 |
|------|---------------|------|
| GDMT / OMT | Guideline-Directed / Optimal Medical Therapy | 指引導向／最佳藥物治療 |
| HF / HFH | Heart Failure / Heart Failure Hospitalization | 心衰竭／心衰竭住院 |
| ICE / TEE | Intracardiac / Transesophageal Echocardiography | 心內／經食道超音波 |
| IPW | Inverse Probability Weighting | 逆機率加權 |
| ISR / TLR | In-Stent Restenosis / Target Lesion Revascularization | 支架內再狹窄／目標病灶再血運重建 |
| IVUS / OCT | Intravascular Ultrasound / Optical Coherence Tomography | 血管內超音波／光學同調斷層掃描 |
| KCCQ-OS | Kansas City Cardiomyopathy Questionnaire Overall Summary | 堪薩斯城心肌病變問卷總分 |
| LAAC | Left Atrial Appendage Closure | 左心耳封堵 |
| LVEF | Left Ventricular Ejection Fraction | 左心室射血分數 |
| MAC / MLC | Mitral Annular / Leaflet Calcification | 二尖瓣環／瓣葉鈣化 |
| MACE / MAE | Major Adverse Cardiovascular / Adverse Events | 重大不良心血管事件／重大不良事件 |
| mITT | Modified Intention-to-Treat | 修改版意向治療分析 |
| MPH | Microporous Polysaccharide Hemospheres | 微孔多醣體止血球 |
| M-TEER / T-TEER | Mitral / Tricuspid Transcatheter Edge-to-Edge Repair | 二尖瓣／三尖瓣經導管緣對緣修補 |
| NIRS-IVUS | Near-Infrared Spectroscopy–IVUS | 近紅外光譜-血管內超音波 |
| OHCA / PEA / ROSC | Out-of-Hospital Cardiac Arrest / Pulseless Electrical Activity / Return of Spontaneous Circulation | 院外心跳停止／無脈性電氣活動／自發循環恢復 |
| TAVI / TAVR / TTVR | Transcatheter Aortic / Tricuspid Valve Replacement | 經導管主動脈瓣／三尖瓣置換 |
| VA-ECMO | Venoarterial Extracorporeal Membrane Oxygenation | 靜脈-動脈葉克膜 |

---

<!-- _class: lead -->
# 謝謝聆聽
## Q & A

**讀書會共筆整理人：謝慕揚 MD, PhD, FESC**
心臟內科｜結構性心臟病介入

*本文件為讀書會共筆之教學整理，*
*僅供醫療專業同仁臨床教學交流參考。*
