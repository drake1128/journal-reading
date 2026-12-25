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
  section.divider h1 { color: #ffffff; border-bottom: none; font-size: 2.4em; text-align: center; }
  section.divider h2 { color: #ffffff; font-size: 1.5em; text-align: center; font-weight: bold; }
  section.divider h3 { color: #ffe082; font-size: 1.2em; text-align: center; font-weight: normal; }
  section.divider p, section.divider strong { color: #ffffff; }
  section.bignum { background-color: #1a2740; color: #ffffff; text-align: center; }
  section.bignum h1 { color: #ffffff; font-size: 3.2em; border-bottom: none; }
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
  blockquote { border-left: 4px solid #ba181b; background-color: #fff5f5; padding: 0.5em 1em; font-size: 0.9em; }
  pre { background-color: #f5f6fa; color: #2d3436; border: 1px solid #dcdde1; border-radius: 8px; padding: 0.8em; font-size: 0.68em; }
  pre code { background-color: transparent; color: #2d3436; }
  code { background-color: #f1f2f6; color: #2d3436; padding: 2px 6px; border-radius: 4px; }
  strong { color: #ba181b; }
  footer { color: #787878; font-size: 0.6em; }
  section.small-text { font-size: 0.72em; }
  section.abbr { font-size: 0.60em; }
  .qr { position: absolute; right: 40px; bottom: 80px; text-align: center; font-size: 0.65em; color: #555; }
  .qr img { width: 110px; height: 110px; border: 1px solid #dcdde1; }
footer: '謝慕揚 MD, PhD, FESC | Weekly CV Journal Review | 2026-12-19 ~ 2026-12-26'
---

<!-- _class: lead -->
# 每週心血管期刊文獻回顧
## Weekly Cardiovascular Journal Review
### 2026-12-19 ~ 2026-12-26

**讀書會共筆整理人：謝慕揚 MD, PhD, FESC**

涵蓋期刊：NEJM｜Lancet｜EHJ｜JACC 系列｜Circulation 系列｜EuroIntervention

📱 每篇 Top Pick / 文獻附 QR Code，可掃描跳轉原文

---

# 🎯 本週主題與固定欄目

## 每個決定都是取捨 (trade-off)

**本週六大固定欄目**：

1. ⭐ **Top 5 Picks** — 跨期刊精選
2. 🫀 **TAVI Section** — 女性選瓣、族群影響、低風險長期後果
3. 🔧 **TEER Section** — 三尖瓣 T-TEER 時機、M-TEER 麻醉
4. 📚 **Honorable Mentions** — 影像、EP、HFpEF、HCM 更新
5. 🔬 **Case Reports** — 結構／冠狀動脈介入搶救 × 5
6. 📖 **參考文獻 + 縮寫對照**

> 年末假期週、大 RCT 偏少，但主題清楚：BEV vs SEV、LAAC 抗栓、女性選瓣——**沒有全贏的選擇，只有權衡**。

---

# ⭐ Top 5 Picks

| 試驗 / 主題 | 期刊 | 關鍵數字 |
|------|------|----------|
| **BEV vs SEV** 真實世界 | *Circ Interv* | 30 天安全事件 **20.1% vs 28.0%**；壓差 +2.03 mmHg；1 年打平 |
| **ANDES** LAAC 後抗栓（1 年） | *JACC* | 晚期裝置血栓 (DRT) **4.7% vs 1.2%**（探索性） |
| **AI-ECG** 篩陣發性 AF（81 萬筆） | *Circ EP* | AUROC **0.809**；AF 前 **~2.5 年**示警 |
| **長期運動量與 CVD**（22.5 萬人） | *Eur Heart J* | 持續達標 HR **0.77** |
| **基因風險 CAD→ICM**（128 萬人） | *Circulation* | DCM 罕見變異 OR **3.36** |

---

<!-- _class: divider -->
# Pick #1
## BEV vs SEV（真實世界）
### 瓣膜選擇的取捨 — 安全 vs 血流動力學

---

# BEV vs SEV — 設計

**Singh A, et al.** *Circ Cardiovasc Interv* 2026.
🔗 [DOI: 10.1161/CIRCINTERVENTIONS.126.017159](https://doi.org/10.1161/CIRCINTERVENTIONS.126.017159)

- 美國 **8 中心**、2012–2023 經股動脈 TAVR，n = **2,996**（BEV 2,177／SEV 819）
- **工具變數 (instrumental variable)** 設計：以醫院／術者瓣膜偏好當「準隨機」分派
- 估計適用於「瓣膜選擇取決於醫師偏好」的病人（約 43%）
- 共同主要終點：VARC-3 30 天早期安全 + 1 年臨床效益

<div class="qr">
<img src="data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAMYAAADGAQAAAACh4MLwAAABhUlEQVR4nO2YMW7cQAxFn5YCtqRukKNQN8iRjNyMPopuMCoX4OKnmF07QJwUKWIWHgiags3DJz4/pUV8fO6XPxTgqwJoANiIAjyLACDq89kuEJKA6wgb4GmSRgfdLsCy7PiP2/Z627geO+ey/meCv1fOl6sSwPOTCH4/6+P2XM9dx2bn91ZsghXu33TfwHN1cXZge/fp2wN08alLUkHBbaNAkpQ9dAs8ceFZLo0wZbXQDSnxlNKkOd8gNJqwCU8bAWFSAQSuFmwjagoFBeVZjXTLImZDy2XS7G8LthEz4iVphJS4eswQNMBlA1NOhzZik3BNucpTA5OqixcoAEya21FBFzYlrplcRZSrPBvNEE97vmdDu/hUgiiiCFPa4EHYgi1tRoPyuYTQhk3PyaapoQZdZsgAsMkz95DRxKfv31lS2rHct8dI6bK/EaacjgAgrEnWT7YRGswlc66+DdjeKq8QOl507LjWc2/SU0kmlefMU3Xxwi8+9dQIDdQl65evf1z/VPkJLa9SgE9Twr0AAAAASUVORK5CYII="><br>📱 Scan DOI
</div>

---

<!-- _class: bignum -->
# 20.1% vs 28.0%
## 30 天早期安全事件 — BEV vs SEV
### 偏好驅動族群：BEV 絕對下降 **25.4 個百分點**

BEV 較少 **中風**（−3.88 pp）、**新節律器**（−13.22 pp）、血管/結構併發症
但 BEV **平均壓差較高（+2.03 mmHg）**｜**1 年臨床效益無差異**

---

# BEV vs SEV — 臨床啟示

> ⚖️ **這是取捨，不是對錯**

- 要少一點 30 天併發症（血管、中風、節律器）→ 偏 **BEV**
- 要好一點血流動力學（大瓣口、低壓差）→ 偏 **SEV**
- **1 年臨床結果其實打平**

**年輕／低風險病人**：血流動力學與未來冠狀動脈通路、瓣中瓣空間也要一起想
（觀察性＋工具變數，非隨機證據）

---

<!-- _class: divider -->
# Pick #2
## ANDES（1 年）
### 左心耳封堵後：短期抗凝 vs 雙抗血小板

---

# ANDES — 設計與結果

**Rodés-Cabau J, et al.** *J Am Coll Cardiol* 2026.
🔗 [DOI: 10.1016/j.jacc.2026.10.049](https://doi.org/10.1016/j.jacc.2026.10.049)

- 隨機試驗，非瓣膜性 AF 行左心耳封堵 (LAAC)，n = **510**（平均 77 歲、35% 女）
- DOAC（短期抗凝）vs 雙抗血小板治療 (DAPT)

| 項目 | 結果 |
|------|------|
| 早期出血 | **DOAC 較少**（優勢維持到 1 年） |
| 血栓栓塞 | 兩組無差異 |
| **晚期裝置血栓 (DRT)** | **DOAC 4.7% vs DAPT 1.2%** |

<div class="qr">
<img src="data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAMYAAADGAQAAAACh4MLwAAABoElEQVR4nO2YMW4jMQxFn6wBUmqAHMBH0dws8JFyA/ooPkAAqjTAwU8h2ymywQJbrFlEUDEzbB7+J0Vqivjz2g8/BOA3AsgBqjR3tClkj+ezHaBLAhjbdT3Xy1YleQbdDkApG6MAL5e3pRmjLP+Z4C+Rfj2eop0Y27MIfo6cGW8L7EdLw7YAgoVexb6+C2hiZGC716n3xwZy1OnCPDQG+9EZBDYDCc5e5B2osoD4elUC3ZB3OQE0k4xm0OUZPEX3jlAdmlXvVVIW3ZBMUtAnJ82iZWGr3qszna3eJUuTb0iaVFVGU/U8+WaSaIqmaCZZpKrTqdt9QJoPKdgk6NV7NAuIplT5Fs2CHsx8sxtqCrb+aKk0m4bm0G2BOXis+9FvnxrX1RPMIQdgL6WsPUbZS4lRGNsytgRsaC4HqBJMizPk28JYgRraX31fHVg+qJFhRrrfs8ZWL9vLZZMT9GvJ4al36NWhSbJpaA5Pv+5ZcIZejiadnkLwfT10ewzAACl61v2e1bSvCPbS68car0l0A6g+W7zd2muKvlB+/3H9U+QTOUE7Po1lRQoAAAAASUVORK5CYII="><br>📱 Scan DOI
</div>

---

# ANDES — 臨床啟示

> ➰ **「安全」要看到底，不是只看早期**

- DOAC 減少早期出血 ✔
- 但晚期 **裝置血栓訊號** 浮現，尤其 60 天後降為單一抗血小板者
- 作者定調：**探索性、假說生成**；未針對 1 年 DRT 設計檢定力、缺獨立判定委員會

**實作**：LAAC 後降階抗栓者，安排 **TEE / CT 影像追蹤** 確認無 DRT

---

<!-- _class: divider -->
# Pick #3
## AI-ECG 篩檢陣發性 AF
### 單導程竇性心電圖 × 81 萬筆

---

# AI-ECG — 設計與結果

**Fan S, et al.** *Circ Arrhythm Electrophysiol* 2026.
🔗 [DOI: 10.1161/CIRCEP.126.014868](https://doi.org/10.1161/CIRCEP.126.014868)

- 橫斷面，中國 Heartvoice-ECG 資料庫（2021–2025）
- **812,547 筆**單導程竇性 ECG、15,722 名病人
- 陣發性 AF (PAF) 組 5,731 vs 非 PAF 9,991

| 指標 | 數值 |
|------|------|
| 病人層級 **AUROC** | **0.809**（跨性別/年齡穩定） |
| 提早示警 | 首次 AF 記錄前 **~2.5 年** 風險分數升高 |

<div class="qr">
<img src="data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAMYAAADGAQAAAACh4MLwAAABlElEQVR4nO2YQcrdMAyEP8eBLpUbvKPY0JO9m/kdJQcoKMuAw3Rhp6Xwl0IX/9PiF1nYaDOMNJrISXwc1/KXBHxlADlAljolq3UbRJb+fmwLFEkcdeXVIe81S/IIvC1AShVr3XRtXI/GkdZPRvBxrPfh9f1HknN9OoJ/Z47arXHUvNcw2JAXSVnKEjYP8ghauHXq5dcHxNApugNKN3Wb1xDYBl13KTHJS7cI2GbmTIkjAfLXas+81yBawBo2fQGY9Q2DrYPUMHVTjlLTodOCNY2uc7JaD8HbAiXrqb2mjWvj3Mq1kT3G7FWTWnakJidLQAzekBegW9OwAwBC9Vv20indWqx+sybn3IAXRz0fDfjmMfpt+kKTlL3IGbMuAG8MIXRKdoBuyh6n3womTFCyz/aL4vUjxvSwUdYSw7MWjpRSWq11XtorMJaaAFq49yy4tnI9nudGJ4wveBnzba5+MH8y34/tzlg7U70ektPH9vV+bH/wNh0BwuwyY89qY/COZ4cYNf29Z8E0BSgxfCF9vXH9V+Yniu9MQzXSuyoAAAAASUVORK5CYII="><br>📱 Scan DOI
</div>

---

<!-- _class: divider -->
# Pick #4
## 長期休閒運動量與 CVD
### 「持續達標」比「衝高量」重要

---

# 長期運動量 — 設計與結果

**Zhang T, et al.** *Eur Heart J* 2026.
🔗 [DOI: 10.1093/eurheartj/ehag1029](https://doi.org/10.1093/eurheartj/ehag1029)

- 3 大美國世代、**225,245 人**、重複測量橫跨 30 年、追蹤 24.7 年
- 終點：MI＋中風＋冠狀動脈再血運重建複合（24,766 事件）

| 發現 | 內容 |
|------|------|
| 劑量反應 | **L 形**；>40 MET-h/週趨平 |
| 持續達標（100%，≥7.5 MET-h/週） | 複合 CVD 風險 **降 23%（HR 0.77）** |
| 中途增加運動量 | 風險較低；降為低量者回到高風險 |

<div class="qr">
<img src="data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAMYAAADGAQAAAACh4MLwAAABkklEQVR4nO2YQW7cMAxFn0wBXWpu0KNwbhb0ZvRRcgN6WUDG70KeyaJNFl0kXEQQYMPcPFD8X6Sb+Pc6t3cC8B0BlACWzpDS51iJ9Pn1bBu4dB1sH2GJScoKeduA1u6MsNw57u0GR+ufTPBx5GjnDcYvjvsXEfy9+vUc6snZfD4+FGETdPYJNvc+og9xVGB70+lzAzV02lmmcTAJjt1gibaA96J0RjB0WQduilkib0gxYYJJtjhxZRE22XMnpgBnqADbBvy+7fNosJ8/dd6YoNd7CZ0qHrkKKZQuhalC3i4PmSBpjgAYquEhG7glP5KzNXt9uSzlcwneW9JqjYIhSUuws4QWUK5DRIr1MqEKm7QsbkHaqroSbNvq2TreR0x2YFVglXqT5ghLt0SJpVfxEIWlg1u6FOtjGTZJUi5IwNeNX4It4TFnrQ7EsohO3+asyX62F1ZPkjW0sIpNAX45CV7jTJ9z1p0RHc6bT/Y68+lj7ZL6CIZqzKcofbWX11VVSAtvOlX6o/Utcte3739c/xX5AyooLQYJ2wADAAAAAElFTkSuQmCC"><br>📱 Scan DOI
</div>

---

<!-- _class: divider -->
# Pick #5
## 基因風險與 CAD→ICM
### 為什麼有些冠心病走向心肌病變

---

# 基因 × ICM — 設計與結果

**Supriami K, et al.** *Circulation* 2026.
🔗 [DOI: 10.1161/CIRCULATIONAHA.126.081681](https://doi.org/10.1161/CIRCULATIONAHA.126.081681)

- 4 大族群共 **1,279,221 人**（UKB、MGB、All of Us、MVP）
- 擴張型心肌病變 (DCM) 罕見變異（含 TTN）＋ DCM 多基因風險分數 (PRS)

| 終點 | 數值 |
|------|------|
| 罕見變異 → ICM | OR **3.36**（2.81–4.03） |
| CAD 者 → 新發左心室功能不全 | HR **2.40**（1.61–3.59） |
| CMR（CAD 無心衰） | LVEF 中位 **46% vs 54%** |

<div class="qr">
<img src="data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAMYAAADGAQAAAACh4MLwAAABhUlEQVR4nO2YMY7dMAxEnz8FbCnf4B9FvlpuRh8lBwgglQvQmBSS/6ZIsECKhMUKLiSzGQyHHEqb+P26Hn8IwFcEUAcwOTTrRJ1EtkiBrUmy3qiK6urNJPUs2KCZZNLkzTqWAlt57d43orR/j+DzyDhMKtXt+5EG2603STOha58hp3ed9vb6gCx1+lq9mRR1nRJgezCOMo7COauiAOO49iR6w+RRfXY5yU2eR2+zxcFqIJKy6K0zibLO1Jv1FjWD3lYPobp1boQeKXh7wHnt52xu19Pf93btWE9SC8vrp59KAnLwdiv/ZfEAZNGbPKpPPJO6THqj0NRbgRjH9XTgrWfRm3WsE9WDpg5VOXhD8jmETEjUNWGmwPbL3Lt4o2Xx+uqSx9hibCztsW1HAr0Vxg5Y6HqqCAblxxklQy08ZgaBt34ytm0nSOQL0Gy5w/yXxOvvSP1WAJo6MSfM/4/tg7eoTnVoAWlmy3XPiupRZfKoypHTj3tWwHwSgZbDF7avN66/ivwEW6tQMcnO/8UAAAAASUVORK5CYII="><br>📱 Scan DOI
</div>

---

<!-- _class: divider -->
# 🫀 TAVI Section
## 女性選瓣 × 族群影響 × 低風險長期後果
### Drake 主要臨床方向

---

# TAVI #1 — LANDMARK 女性次分析

**Amat-Santos IJ, et al.** *Heart* 2026.
🔗 [DOI: 10.1136/heartjnl-2026-327990](https://doi.org/10.1136/heartjnl-2026-327990)

- LANDMARK RCT 探索性次分析，**369 名女性**（Myval 193／Sapien 86／Evolut 90）；56% 小瓣環
- 30 天複合安全有效：Myval 19%、Sapien 20%、**Evolut 30%**
- 1 年臨床效益：三者相近（9.5/9.6/10.1%）
- 血流動力學：**Evolut 瓣口最大、壓差最低**；但 **1 年中/重度 PVR Evolut 10.5% vs Myval 2.8%**

> 💡 女性（小瓣環）選瓣：SEV 血流動力學佳，本次分析 PVR 較高、臨床事件相近（探索性）

<div class="qr">
<img src="data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAN4AAADeAQAAAAB6HIMaAAAB4ElEQVR4nO2YMW4kMQwES8sBHHJ/sE/h/sxf0z7FP+CEBrjoCyQbl9gXHczAymaYNIhmsaUhvjzPy9c1+C3+q4gSwKQCJeXCV7+j2qm9QEiCh2mO27S3uyUmKXv2NiAsQ0mtJrsssezZ23Ueh+sg6hzHee8g6Pti8Sifh8/l5J8X9EVRmvvrHJyvAK76QUHfFR9jDIjjfH3JAA54jjGuDdWidRJllEuaylj/+k3ZYgL2YQbLsP2nr1ollqGM8lkufLbcDnt/WQa+SasMZTTtrbRXg8skaeLTEryh2gs8Cg4CeL9yQBEFdd47MmERICmfEHs1uNr6FgICl2mWyzRXWuioVrPWfEmbXYk1nrKCNVmWsEwL6pjBNq+UYYlyJYTAZ8vEuJwwIfaakEwqGjvBtdfBX7Kbqk0k4bM+SLviYnUlmDRrQ2zaHjo19W0GbMcuFNgS35O3GcurknBJ0zL2rLVUWz7tY8o2ftv69vPuICk3aZXR0rcXzjHGOHxyjucVy53EnrfZL4Nd9lvN+TpuEyhWaHzYW8PEeACDADjv+DwKndcB70f0U/tZfEiqc9R5H7epjJdseUPf72BA2FpqvlDWlGCLrou0AD773iIT1jOC5tpiSlaH+6kdvy/5/634Bxb4rKKAvGmjAAAAAElFTkSuQmCC"><br>📱 Scan DOI
</div>

---

# TAVI #2 — 全國 TAVI 普及與高齡 OHCA

**Kobayashi T, et al.** *Heart* 2026.
🔗 [DOI: 10.1136/heartjnl-2026-328824](https://doi.org/10.1136/heartjnl-2026-328824)

- All-Japan Utstein 登錄（2007–2019），≥80 歲 OHCA **577,265 例**（心因性 474,300）
- **2014 年 TAVI 導入後**心因性 OHCA 即時下降（level change −0.357/1000，p<0.001）
- **每多 100 例 TAVI/年 → 心因性 OHCA 較低（IRR 0.981，p=0.03）**；非心因性無此關聯

> 💡 擴大 TAVI 可近性或有族群層級「減少可預防猝死」效益（生態研究、不證因果）

<div class="qr">
<img src="data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAN4AAADeAQAAAAB6HIMaAAAB4UlEQVR4nO2YMY5bQQxD33gGcCnfwEeRb5arzT/K3kC/NCCDKWacbbJJFUTFqvxqCIKfIqeJL+d1+XoH38u/LVEAdClBQZqwxbdnObQXcElwdM12n/3j0YMuKWpy6+A9XEEukk096FGT2z3DNPA82zgfJQD9aXnAkTaHzaXk/w7odzMAwYBnI8/Wzx8TMHEWRHuBo7UGfg2/hgMDXq21W0G0aE2QpjRJU++p95ctT6Br9gDo4X1/qYtWQQ9XeNpMEzZLXgcUJN7fSuiBwhVelFvNLikcU5ekic0eYAXRXoDn7RgceT6eNwYknpDno6InBGkz91HwfRpMlXW7okLX3CFByopKQJppShzT8i6WjxX9y5SATaAHSwwJqpjBkKTwt9/C5nmWTIxbCZ+USl1KqiohPE3rHKwTptKXd9eHxXCyxEAWdTDHtAVgs++fTkV1+w5daav2el8OXNNvw5dWF0Jp9vBNdU20Nllk2tz2W1a37+4gzYV8Bd2Sur1wttbaMHE+2o0erCT2us96Geyy32rOx+suIFmh8egfBRPjABoOcDZsjkTnrcFzeD20v5bHwDlbno92nwq/RsmGvt/BWE2H3SLrNvR3kmHnW1PdfBuwcNrsmslnT6+Htn2/5P+z5U9IK6PUewaMtAAAAABJRU5ErkJggg=="><br>📱 Scan DOI
</div>

---

# TAVI #3 — 低風險病人的長期後果（回顧）

**Elsherbini A, et al.** *Ann Thorac Surg* 2026.
🔗 [DOI: 10.1016/j.athoracsur.2026.12.005](https://doi.org/10.1016/j.athoracsur.2026.12.005)

- 系統性回顧：低風險 AS 做 TAVI 的中長期資料與外科意涵
- 支持在**審慎篩選**的低風險病人（高齡、三葉瓣、良好經股路徑）以 TAVI 替代 SAVR
- 長期須顧及：耐久性、PVR、節律器、**未來冠狀動脈通路與再介入（瓣中瓣）**

> 💡 **年輕／低風險 ≠ 一律 TAVI**；第一次怎麼放，決定終身瓣膜策略

<div class="qr">
<img src="data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAN4AAADeAQAAAAB6HIMaAAABz0lEQVR4nO2YMWqdQQyEv7UepJTBB8hFAvLNQo6UAwT0juIbrEuDzKTQvpfKpApR4a3+f7cZhtFopCU+PO8PH7/B5+PfHtEGMAlPbcqFN99RE9GGJFNqg6ckk0zSHoj2AVjrmdfv62sWXLi+PcLruvxHQB8f7YCwje2wHdpRt9953F5uH/Hr6ee3p32pH/ermdxKst1/h97Bur2utRpnY77A+1rrcSS3fXa0d0lZRN/N47arjLuDda0BNhOtZFJBuWxHeZYLz7ndYWNSucplu28Cn8ltSirPNl4py6XNUG6V3R0gytUkazO0ypTlWQAB0SEH11RuBQeeKctlSqCm6rZcUmrf3GyD51AH2+AyHcAthoKRnRcpOyqoO69nEd0mZqI1yXYU1N3QGOu3sh1Stjlw68VD0e4wHUOAKGK033aT7WzgacfQpur2lhV71O1aK+YqoY4AsvMtrpNzRqI1pSltU96GAEzV7ZkdgA6KeUazoboFsB5tTkgIG5pvHyAk8bre1/ry8twyKK728jxxirxtP+qslTotTNXtQXuMSw17x8h8+2cx8/aUX3RdnhDLNxP3t/cdo44nnGk9pvotQM/mbQj3XjwP7frc5P+zx99FX848Gjna6QAAAABJRU5ErkJggg=="><br>📱 Scan DOI
</div>

---

<!-- _class: divider -->
# 🔧 TEER Section
## 三尖瓣 T-TEER 的「時機」 × M-TEER 麻醉
### Drake 的 TEER 操作面向

---

# TEER #1 — TRI-FR 血流動力學次分析

**Donal E, et al.** *Heart* 2026.
🔗 [DOI: 10.1136/heartjnl-2026-328062](https://doi.org/10.1136/heartjnl-2026-328062)

- TRI-FR RCT 預設探索性事後分析，n=300，T-TEER＋GDMT vs GDMT
- 治療效果受基線血流動力學調節：**RAP (p=0.035)、PCWP (p=0.013)、PAPi (p=0.040)**
- **低充盈壓（RAP ≤6 / PCWP ≤11 mmHg）＋高 PAPi（≥3.22）者獲益較大**

> 💡 在右心尚未末期（充盈壓還低）時介入可能獲益更多 — **別等 TR 拖到右心衰末期**

<div class="qr">
<img src="data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAN4AAADeAQAAAAB6HIMaAAAB6klEQVR4nO2YMW5kMQxDn0cGUmpukKPo3yzYm3mOkhvolwN4wC3s7DabpFqMirj7nw1ByCTlJj49j8vnGPyA34EoAUyaoGS68KV3zHJsLxCSgBeN9jrs/bDEJGVNbQPCEiVzieyyxLKmtusErk7Ms/XzqEDoS/D2aG366D7WJD+d0GegNADT4GycbwCu+URCX4G31hpEP99eMoAOj9batSBbtE4yiemSxiTWv3q3bHkCprE+LcP2n7pslViGMqaP6cJHyXRAGZOwZPp2WmUoo6y2O7lcJkkDH5bgBdlegPv11gG4X+kwiQnzPOp5Qge6c+/obHDM84CGqz2J0LcdbPuAyzR2SZBmxUlAGiZNAtfyLnxY2VsmAfgALIFYZUwVO9j2K+UujfjSeZRsjGtfGEtSQNIajKKTkDEJJaYdYSqdvEwCYrogJrsuzqLJi2koQ9L05Q8sfyjJNiAA7bU3bKld0W83uHysu/BfEKZhWTPLYnmCSdPHauaUnduP3UEayu20yig5txfO1lrrPjjf2hXL3cQer6PmJEiyBF8b2VhJUVRbaO2A5QOjg/LWrtyvBW/ZX9DeD842z6O9DmW85LMJ/ev8eQdbtsDeIutu6KvJrFmFHWRlewJgy7vW08fHnl6Pbft5yf9v4G8uI5LnK7UnoAAAAABJRU5ErkJggg=="><br>📱 Scan DOI
</div>

---

# TEER #2 — M-TEER 的極簡麻醉策略（評論）

**Stolz L, et al.** *Eur Heart J Valvular Struct Heart Dis* 2026.
🔗 [DOI: 10.1093/ehjvshd/xwag071](https://doi.org/10.1093/ehjvshd/xwag071)

- 編輯評論：二尖瓣 TEER (M-TEER) 能否從全麻走向**極簡麻醉**（清醒/深度鎮靜＋TEE）
- 延續結構介入「去侵入化」趨勢（如 same-day discharge TAVI）
- 權衡：影像品質（TEE 配合）、呼吸道安全、緊急轉全麻準備

> 💡 對正在建立 M-TEER 流程的團隊，是實務流程設計的參考

<div class="qr">
<img src="data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAMYAAADGAQAAAACh4MLwAAABl0lEQVR4nO2YQYrcQAxFX7UMWcowB5ijqG+QI4U50hwgUIZcJAcIyMuBMj+LsjuLJASySLQYrWy0eai+vlTVxK/juP0mAe8ZQAlg6pZh0vBZyBgl2EKSSbgGTEJlBbYb0NqdvbHfLWN4Z2/LPyb4QyaGvxzPL63d/xfBT7E8vuzrxy/fVrwvldgEC1sDVgS42Cuw3WBrrUFYhmUs+/1ora0V2NCMZLbqIwr0KcoATH3A8H79VmGzvFwuA+8QNfwNJWOKTRqEpvcWqZu6pEGYZBmS8D68Cpupm/qcWcqQeg293YBj5W0FNkvac1/2T2O/F/GQ4bIE77hmw9ao2wIsvr09qcF44miYONasUbeuDFyWYclwldEbyjB1SRBKpr9ZFX+bfotlnEpzFapbMlznsc4FuIi/5TkLptKUQFS5L1x7CN6vsUUVtgSwC28QlkX87ccGMk6wmKdchA3CElz4qbc6deM6R2UM71KvobfHPSs+N/DXD2NrgPcC7yGPe30/1zZOuytQt6tPEwhdw6uG3tr7G9dfZb4DQGxcKzIzEswAAAAASUVORK5CYII="><br>📱 Scan DOI
</div>

---

# TEER #3 — 以臨床徵象讀 TR 的血流動力學（回顧）

**Babazade S, et al.** *JACC Adv* 2026.
🔗 [DOI: 10.1016/j.jacadv.2026.103608](https://doi.org/10.1016/j.jacadv.2026.103608)

- 三尖瓣逆流 (TR) 臨床表現與血流動力學常對不上 → 辨識延遲、時機不一
- 提出框架：把頸靜脈怒張、水腫、腹水、運動不耐讀成「血流動力學語言」
- 對應特定血流動力學異常與臨床表型

> 💡 呼應 TRI-FR：**TR 的「分期」比「嚴重度分級」更能指導介入時機**

<div class="qr">
<img src="data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAN4AAADeAQAAAAB6HIMaAAAB6UlEQVR4nO2YMW7lQAxD3/wxkFK+QY6if7Ngb6Z/lNxALgPog1uMf9JsNtssoiKubKshCA5JzRCfPvfL5zP4GX41RAkwpbJQUiZs8e3VDu0FXBLcgLEzk5lMSdmQ2wswxpXjOhMpNnjb4RjbNwL69NkeL76VD7yOHa7fCOjfh2WxWSwltwD0p6EUcLuPK8eV4wXAVN8I6G/D2xgDfCZPCbDBfYyxN0S7nX51UAf354RffrAsrF86oHRgKqTAYqbD+qN+fosUSqQok9LLokxYtEwHlGACV3rhM1G60ptym5SFpJmOaelBycym3JYJKFOZ5ikJqqcSFFiUxVSAn9FgaqpbqQCLqZPYmYCXNdXtaQvJXG6WzLanTFKyCpgeYihQz1OmAC+Y6TNXQ/AVEx3RJlhgsdQraUpFWyWEpBVhDyWcVLdEqwJwTDO9OOtiV0/wtULO1WpOQ1NTbtOlmJKk9TmTwunKbeFloY+eoPOstUS7wmvVxWW/0LMnXLCzxmzw9Poy9tuGK73lhv5+VxPLxKai8NUe+3G7TpnOK5r09/BtqdsL664GX4G7gfI2dt72hkr4GG7wNkYd1/EcSn96vfZDu3becx2bZzPXMrF+SnjoVrHyC8DUeYuEs99+LDsWLXvC+LnJ/2/D31eKo1yyBrPKAAAAAElFTkSuQmCC"><br>📱 Scan DOI
</div>

---

<!-- _class: divider -->
# 📚 Honorable Mentions
## 其他值得一讀

---

<!-- _class: small-text -->
# 其他值得一讀（1/2）

| 主題 | 重點 | 連結 |
|------|------|------|
| **EpiSA vs 微血管阻塞**（Circ Imaging，1,240 STEMI） | 心外膜梗塞面積 (EpiSA) ≥6% → 心衰複合 22% vs 6%，HR **1.62**；可作 MVO 穩定替代 | [DOI](https://doi.org/10.1161/CIRCIMAGING.126.019971) |
| **PFA 對冠狀動脈的長期影響**（Circ EP，OCT） | 脈衝場消融後 OCT 追蹤冠狀動脈管徑至 ~1.5 年，評估損傷進程/可逆 | [DOI](https://doi.org/10.1161/CIRCEP.126.015393) |
| **HFpEF 頸動脈體過度興奮**（Circ HF） | 頸動脈體化學反射過度興奮致運動換氣失調；dopamine 可調節 — 新介入標的 | [DOI](https://doi.org/10.1161/CIRCHEARTFAILURE.126.014197) |

---

<!-- _class: small-text -->
# 其他值得一讀（2/2）

| 主題 | 重點 | 連結 |
|------|------|------|
| **類肉瘤病＋AVB 的 CMR 分層**（Circ EP） | 「AVB 悖論」：無 LGE 者低風險，支持以 CMR LGE 修正 ICD 決策、避免過度植入 | [DOI](https://doi.org/10.1161/CIRCEP.125.014483) |
| **二尖瓣逆流管理新進展**（Pol Arch，回顧） | 從嚴重度分級走向表型化＋個體化時機；M-TEER／TMVR 角色更新 | [DOI](https://doi.org/10.20452/pamw.17472) |
| **2026 HCM 指引「關注聲明」**（JACC＋Circulation） | 上期收錄之 HCM 指引本週同步刊出 Expression of Concern，臨床應用宜留意後續 | [JACC](https://doi.org/10.1016/j.jacc.2026.12.020)／[Circ](https://doi.org/10.1161/CIR.0000000000001517) |

---

<!-- _class: divider -->
# 🔬 Case Reports
## 結構／冠狀動脈介入搶救 × 5

---

# Case #1 — TAVI 後延遲性左心室瓣膜脫位

**Gojayev F, et al.** *Catheter Cardiovasc Interv* 2026.
🔗 [DOI: 10.1002/ccd.71144](https://doi.org/10.1002/ccd.71144)

- 75 歲男、重度鈣化 AS（Agatston 4210 AU）＋中度 AR，**未預擴張**植入 23 mm SAPIEN 3
- 初始滿意，**第 3 天突發血流動力學惡化** → 瓣膜延遲脫位進左心室
- 外科探查：**鈣化交界持續融合**使瓣膜錨定不穩

> 💡 極鈣化瓣膜不預擴張時，交界融合可能讓 BEV 無法完全展開 — 預擴張與錨定評估很關鍵

<div class="qr">
<img src="data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAMYAAADGAQAAAACh4MLwAAABj0lEQVR4nO2YQYocMQxFn9uGWaogB+ijqG7W5Ei5getAAXs5oOZn4a7KIhMCWSRajKiFC20esvQluYiP7Xn7jQM+PYAGQJXq8MDDViA9UrC5pKouSepVqpJGBrYbUMrOfLS5t/kAmKX9Y4I/eI6A4GDu/4vgF2vX6Xn/Vqzv99EysQkavMXB3AWYmBnYzjodfn1AljpdNggI02Up2IZz6hvWr98sbKawHnjgWAfPoW9ogKkO6tLe4TXPnUpAWA9THS4J62E52AbgQOBS1/DVuVKwqWNd6lLHxIpeknxTr9IKHdareuSpU/UADQ8I/AWWJt9i5ZutolCafHt5wlQHkhpHKQ/mnqOfeh1e1cO0elaY8sQtIOYDaHNv0OB9SzKH+DWKB9QBeMI5pKqDLzVOwTZgzSHqQOCrtyZgu4FLYu4x9zC9jZfKJci3c8/iKJu3WeAoG2XLwgaAB0h6v3fpaw59+7kDAs9S6qCUHesJ2M49y3odGzaezev3Lb5kuNNrz6KemwJ4jjotn29cf+X5Ab3BQCjI9QiVAAAAAElFTkSuQmCC"><br>📱 Scan DOI
</div>

---

# Case #2 — 年輕女性早期生物瓣二尖瓣衰敗

**Maurya P, et al.** *Catheter Cardiovasc Interv* 2026.
🔗 [DOI: 10.1002/ccd.71109](https://doi.org/10.1002/ccd.71109)

- 27 歲女，二尖瓣置換後 **6 個月內**生物瓣失能
- 原因：環與瓣葉廣泛 **pannus（纖維組織增生）**；球囊擴張失敗 → 再換瓣
- 早期（<5 年）pannus 極罕見

> 💡 育齡女性選瓣兩難：生物瓣懷孕較佳，但年輕族群衰敗早 — 要講清楚終身策略與再介入

<div class="qr">
<img src="data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAMYAAADGAQAAAACh4MLwAAABlElEQVR4nO2YQWojQQxFX1kFWVaDD+CjyDeYIw25WflABvUyoObPot0OAwkMszBaRNSiC20e0ldJ6ia+tu30jQN+PIACwDQVnniOPZCeJdhckkng0jTJJEUFthPQ2pX1CvT1N8Da+osJvrZ+fNwsYb3Z+uvFBP/g8a21dpnbZZZhO/QWMCagQno76jT8eYAqdbpbIM0celoJtnDAJAtnzOe1BJuUkDh44owJXkVvmhYADEnTwq1OTjUVKFC4hUtizBw12OJI6JA0FY/OVYJNc3/QTJMhhizK6C18j5s0AdPMKnXaGe8mtg6Q59gaJrYlSvQsPfKYQxbsqqsRt708ST6LFNzK6I0xTXMPnaQcqhG3046X63Vb6DzOx1JlRrJwCxhKsID9uavAdswhgGmCK6jB1lkXwFL9vmyN7PQ7lkX2U5fEet0uM4fegsTztQTfmcLBLZDEU28lev1fu4ykj8uU3lmvBeL2uQO+iQaKWwPGLKC3Dgj6UF+XPMfW3e5LnovoDcACC98nEPAafaH9/OP6L88fEANN6MAfijAAAAAASUVORK5CYII="><br>📱 Scan DOI
</div>

---

# Case #3 — 動脈瘤樣冠狀動脈的逆行性溶栓 (ICART)

**Lim PO, et al.** *Catheter Cardiovasc Interv* 2026.
🔗 [DOI: 10.1002/ccd.71138](https://doi.org/10.1002/ccd.71138)

- 高血栓負荷的**動脈瘤樣冠狀動脈**阻塞
- 將溶栓劑送到阻塞**遠端後方**（intracoronary artery retrograde thrombolysis, ICART）
- 紅血栓為主、血流停滯讓藥物高濃度滯留，恢復順向血流後再循環

> 💡 STEMI 常規溶栓無益，但在動脈瘤樣高血栓負荷特殊解剖，ICART 是有生理依據的創新策略

<div class="qr">
<img src="data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAMYAAADGAQAAAACh4MLwAAABnElEQVR4nO2YPW7cQAyFPy4FbDkCfAAfhbpZkJvNHiUHCMApDVB4KWZjN3ECpNidwmwk4TUf+PNAysSf47x8IsCXAigBXCqiiGozkVHPZ7tASAI2cH2/Ji4pV8jbBTA7GEbr2/gGMGx7MMG/FCXFjXE8jeBTJWy/2Ws/X/sybBug+RgH4xDQxFiB7QI3MwM8wzO2cZxmtq/AhmYkBdX0Hkt4yDjMbGuC2LjdPx9K8GlIXRkFkoqgdQjlCt6LMqTu+f4SvkpNkaSMah3CMyTRerU12BIImmia9ZW6r5K3yaNqfRJ6LtRvAE20TuuuXnMteT7bBfAM/bCCIt7suEpv+xoekijvU+A57XeZfkuq9Zm0OaRzYNdgi3unZUy8alomb6GkmopwySWalvG3AFxdUoEnEGvcCx97iCeuDjHdeAm2BHDJ1YEiPNfxt5DEMKCarkkR9ViCvyhmB8S5xzYMbrazyt6bAeF5b7xqXepr9NuHcu6YmSdmB60vkLffd1br16Je8tzCf+71skhNAXzeMuASxBpzal//uP5L+QW7pD11/Jfc9gAAAABJRU5ErkJggg=="><br>📱 Scan DOI
</div>

---

# Case #4 — 異常起源迴旋支（源自 RCA）的 PCI

**Yılmaz MM, et al.** *Catheter Cardiovasc Interv* 2026.
🔗 [DOI: 10.1002/ccd.71136](https://doi.org/10.1002/ccd.71136)

- 60 歲男 ACS；左系統無迴旋支，**迴旋支異常起源於近端 RCA**，take-off 嚴重成角、主動脈後走行
- 導管支撐不足、解剖不利，介入極具挑戰

> 💡 異常起源冠狀動脈通常良性，但一旦成犯罪血管，**導管選擇、支撐、路徑規劃**是成敗關鍵 — 術前 CT 釐清走行

<div class="qr">
<img src="data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAMYAAADGAQAAAACh4MLwAAABnklEQVR4nO2YTYpcMQyEP7cNvVRDDtBH0bvZMEfKDdyQi+QAAb3lgB6VhbsngfxBFjNajFbP1KYol6R6buL3dZz+AMAHAigAugSeeNoS0vP9uZ3AJQEJXc/noEuKCrqdgNY29g2bY38C2Nt4Ywb/QG7nr1tyY9/ei8EvNV6/juvnZnO7xqjCDYVL6uG5jlKXFEV64dZaA87hPXzs29Fau9TQbVV42kzTaxXQDYUDXTNN2Hwca3CTetxtljg2wWv4DQU96JoKl2YP73XuVBPTMlsPl4TNtCLcpAAcXK/qVdFNivvGx8RSr4jfNPvjWrHZNbNQn85lfkDhd2Jl/IbNHp44kKZCfgu/C2VaPMF7Eb+FY+oSpsQlpamGbgPQ3rKhffsiRjKMl0uU2PX3dUCaEnqwZl0B3X7KIdA1wdcoLsEtYM0NABLvUWS+Pf6z9m3FpHOQeL4tg78grW3A0Z7G3uDWLtTIvT+QleJerlN6Zt8KcFu511efsiITUGJnDUAwTAc3LI7h/dslP1W400efhnN/dhB4jT5tH29c/4V8B2MeVMuEEz0XAAAAAElFTkSuQmCC"><br>📱 Scan DOI
</div>

---

# Case #5 — 近期術後高風險 PE 的全身溶栓

**Chaker A, et al.** *BMJ Case Rep* 2026.
🔗 [DOI: 10.1136/bcr-2026-272677](https://doi.org/10.1136/bcr-2026-272677)

- 50 多歲女，腹腔鏡闌尾切除**術後第 15 天**高風險肺栓塞 (PE)：低血氧、乳酸↑、需升壓劑
- 當地無導管治療／取栓 → 多專科討論後給 **全劑量 tenecteplase 全身溶栓**，血流動力學改善

> 💡 近期手術是溶栓相對禁忌，但病人瀕危、無導管治療可及時，全身溶栓仍可能救命 — 關鍵在風險-效益權衡

<div class="qr">
<img src="data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAMYAAADGAQAAAACh4MLwAAABmklEQVR4nO2YMW4cMQxFH1cCttTcIEehbuaraY7iG1ClAQ5+Cjlx402RYleFWQ30mwdyyC/KxPdx3R4I8KMACoAS0FSkbCuRnq9nu4FLApiWcA+KpNghbzfArNNGCS7rCUyrTyb4tzL7xwGcdfYXETxW2riH0/RxvIrge0Ua4B8H9zgr0JS7sJ1mxuz3gPlWgsvMjh3Y0IpAUkIJXwdbzJDZ7Tjt16hQNK6DynlZ3yJv4YCCIhWJNsAVO8zeCpTE4DIE4gSsxS5+Ors0Esz6dZCg9z1q+tkCn6ND4dIoW/QCCrJJgQLaSKBpF69vqrPbgR2+svd0gochjcQTyteHsu1S06JRwsHX5S1hFzaNxKWhIPEiZRtswhZOU4lVyrEKukufLvfk7wyhhG/DNhJnlVUjgdUOr2e7gReNtdFUqLiCPbz+xjQzq1BnX0mrkG1swfZnz8qmy96AfDrBo1D4KmsJZxkrm/TC154F0MZ1eHLm3ON/+wyHs7z3NXj32E/XpUirVbMJvMQ2nhUAZRlWuGIfr7efN67/Un4DVBol8eJ62C8AAAAASUVORK5CYII="><br>📱 Scan DOI
</div>

---

<!-- _class: lead -->
# 💎 Take Home Message

### 1. **BEV vs SEV 是取捨** — 30 天安全（少中風/節律器）vs 血流動力學；1 年打平
### 2. **LAAC 抗栓「安全看到底」** — ANDES 1 年 DRT 4.7% vs 1.2%（探索性）；降階後追影像
### 3. **AI-ECG 提早 ~2.5 年示警 AF** — AUROC 0.809
### 4. **運動「持續達標」勝衝高量** — HR 0.77，現在開始仍有益
### 5. **基因解釋 CAD→ICM** — DCM 罕見變異 OR 3.36；CAD 者 HR 2.40
### 6. **TAVI**：女性小瓣環 SEV 血流佳但 PVR 較高；低風險 ≠ 一律 TAVI
### 7. **TEER 聚焦三尖瓣時機** — 充盈壓還低時介入獲益大；別等右心衰末期

---

<!-- _class: small-text -->
# 完整參考文獻 (1/2)

**Top 5 Picks**：
1. Singh A, et al. BEV vs SEV multicenter cohort. [*Circ Cardiovasc Interv* 2026.](https://doi.org/10.1161/CIRCINTERVENTIONS.126.017159)（PMID 43230671）
2. Rodés-Cabau J, et al. ANDES 1-year. [*J Am Coll Cardiol* 2026.](https://doi.org/10.1016/j.jacc.2026.10.049)（PMID 42967234）
3. Fan S, et al. AI-ECG for PAF (800k). [*Circ Arrhythm Electrophysiol* 2026.](https://doi.org/10.1161/CIRCEP.126.014868)（PMID 43231247）
4. Zhang T, et al. Long-term physical activity & CVD. [*Eur Heart J* 2026.](https://doi.org/10.1093/eurheartj/ehag1029)（PMID 43219165）
5. Supriami K, et al. Genetic risk CAD→ICM. [*Circulation* 2026.](https://doi.org/10.1161/CIRCULATIONAHA.126.081681)（PMID 43231104）

**TAVI Section**：
6. Amat-Santos IJ, et al. LANDMARK women subanalysis. [*Heart* 2026.](https://doi.org/10.1136/heartjnl-2026-327990)（PMID 43113385）
7. Kobayashi T, et al. Nationwide TAVI & OHCA (Japan). [*Heart* 2026.](https://doi.org/10.1136/heartjnl-2026-328824)（PMID 43051980）
8. Elsherbini A, et al. TAVI in low-risk: long-term. [*Ann Thorac Surg* 2026.](https://doi.org/10.1016/j.athoracsur.2026.12.005)（PMID 43240681）

---

<!-- _class: small-text -->
# 完整參考文獻 (2/2)

**TEER Section**：
9. Donal E, et al. TRI-FR haemodynamics & T-TEER. [*Heart* 2026.](https://doi.org/10.1136/heartjnl-2026-328062)（PMID 42850060）
10. Stolz L, et al. Minimalist anaesthetic M-TEER. [*Eur Heart J Valvular Struct Heart Dis* 2026.](https://doi.org/10.1093/ehjvshd/xwag071)（PMID 43230102）
11. Babazade S, et al. Clinical signs & TR hemodynamics. [*JACC Adv* 2026.](https://doi.org/10.1016/j.jacadv.2026.103608)（PMID 43227541）

**Honorable Mentions**：
12. Beijnink CWH, et al. EpiSA vs MVO. [*Circ Cardiovasc Imaging* 2026.](https://doi.org/10.1161/CIRCIMAGING.126.019971)（PMID 43237121）
13. Tam MTK, et al. Coronary OCT after PFA. [*Circ Arrhythm Electrophysiol* 2026.](https://doi.org/10.1161/CIRCEP.126.015393)（PMID 43231254）
14. Hope K, et al. Carotid body in HFpEF. [*Circ Heart Fail* 2026.](https://doi.org/10.1161/CIRCHEARTFAILURE.126.014197)（PMID 43237134）
15. Bawaskar P, et al. CMR risk in sarcoidosis + AVB. [*Circ Arrhythm Electrophysiol* 2026.](https://doi.org/10.1161/CIRCEP.125.014483)（PMID 43231245）
16. Salvi M, et al. Mitral regurgitation: advances. [*Pol Arch Intern Med* 2026.](https://doi.org/10.20452/pamw.17472)（PMID 43147080）

**Case Reports**：17.–21. Catheter Cardiovasc Interv / BMJ Case Rep 2026（見講義）

---

<!-- _class: abbr -->
# 縮寫對照表 (1/2)

| 縮寫 | 全名 (英文) | 中文 |
|------|------------|------|
| TAVI/TAVR | Transcatheter Aortic Valve Implantation/Replacement | 經導管主動脈瓣置換 |
| BEV / SEV | Balloon-Expandable / Self-Expanding Valve | 球囊擴張瓣／自膨瓣 |
| THV | Transcatheter Heart Valve | 經導管心臟瓣膜 |
| VARC-3 | Valve Academic Research Consortium 3 | 瓣膜研究終點標準 v3 |
| PVR/PVL | Paravalvular Regurgitation / Leak | 瓣周逆流／瓣周漏 |
| AS / AR | Aortic Stenosis / Regurgitation | 主動脈瓣狹窄／逆流 |
| SAVR | Surgical Aortic Valve Replacement | 外科主動脈瓣置換 |
| PPM | Permanent Pacemaker | 永久性心律調節器 |
| LAAC | Left Atrial Appendage Closure | 左心耳封堵 |
| DRT | Device-Related Thrombosis | 裝置相關血栓 |
| DOAC / DAPT | Direct Oral Anticoagulant / Dual Antiplatelet Therapy | 直接口服抗凝劑／雙抗血小板 |
| AF / PAF | (Paroxysmal) Atrial Fibrillation | （陣發性）心房顫動 |
| AI-ECG | AI–Electrocardiogram | 人工智慧心電圖 |
| AUROC | Area Under ROC curve | ROC 曲線下面積 |
| MET-h | Metabolic Equivalent–hours | 代謝當量-小時 |

---

<!-- _class: abbr -->
# 縮寫對照表 (2/2)

| 縮寫 | 全名 (英文) | 中文 |
|------|------------|------|
| CAD / ICM | Coronary Artery Disease / Ischemic Cardiomyopathy | 冠狀動脈疾病／缺血性心肌病變 |
| DCM / PRS | Dilated Cardiomyopathy / Polygenic Risk Score | 擴張型心肌病變／多基因風險分數 |
| LVEF | Left Ventricular Ejection Fraction | 左心室射血分數 |
| MI / STEMI | (ST-Elevation) Myocardial Infarction | （ST 上升型）心肌梗塞 |
| MVO / EpiSA | Microvascular Obstruction / Epicardial Surface Area of MI | 微血管阻塞／梗塞心外膜面積 |
| CMR / LGE | Cardiovascular MR / Late Gadolinium Enhancement | 心臟磁振造影／延遲釓增強 |
| ICD / AVB | Implantable Cardioverter-Defibrillator / AV Block | 植入式去顫器／房室傳導阻滯 |
| PFA / OCT | Pulsed-Field Ablation / Optical Coherence Tomography | 脈衝場消融／光學同調斷層 |
| HFpEF | HF with Preserved Ejection Fraction | 射血分數保留之心衰 |
| T-TEER / M-TEER | Tricuspid / Mitral Transcatheter Edge-to-Edge Repair | 三尖瓣／二尖瓣緣對緣修補 |
| TR / MR | Tricuspid / Mitral Regurgitation | 三尖瓣／二尖瓣逆流 |
| GDMT | Guideline-Directed Medical Therapy | 指引導向藥物治療 |
| RAP/PCWP/PAPi | Right Atrial Pressure / PCWP / Pulm Artery Pulsatility Index | 右房壓／肺楔壓／肺動脈搏動指數 |
| PE / OHCA | Pulmonary Embolism / Out-of-Hospital Cardiac Arrest | 肺栓塞／院外心跳停止 |
| HCM | Hypertrophic Cardiomyopathy | 肥厚型心肌病變 |

---

<!-- _class: lead -->
# 謝謝聆聽
## Q & A

**讀書會共筆整理人：謝慕揚 MD, PhD, FESC**
心臟內科｜結構性心臟病介入

*本文件為讀書會共筆之教學整理，*
*僅供醫療專業同仁臨床教學交流參考。*
