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
  section.bignum h1 { color: #ffffff; font-size: 3.3em; border-bottom: none; }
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
  section.ref { font-size: 0.6em; }
  section.abbr { font-size: 0.62em; }
  .qr {
    position: absolute;
    right: 40px;
    bottom: 80px;
    text-align: center;
    font-size: 0.65em;
    color: #555;
  }
  .qr img { width: 110px; height: 110px; border: 1px solid #dcdde1; }
  section:has(.qr) blockquote, section:has(.qr) ul { margin-right: 130px; }
footer: '謝慕揚 MD, PhD, FESC | Weekly CV Journal Review | 2026-11-27 ~ 2026-12-04'
---

<!-- _class: lead -->
# 每週心血管期刊文獻回顧
## Weekly Cardiovascular Journal Review
### 2026-11-27 ~ 2026-12-04

**讀書會共筆整理人：謝慕揚 MD, PhD, FESC**

涵蓋期刊：NEJM｜Lancet｜EHJ｜JACC 系列｜Circulation 系列｜EuroIntervention

📱 每篇 Top Pick / 文獻附 QR Code，可掃描跳轉原文

---

# 🎯 本週主題與固定欄目

## 非劣不等於一樣好，沒差異不等於等效

**本週六大固定欄目**：

1. ⭐ **Top 5 Picks** — 跨期刊精選
2. 🫀 **TAVI Section** — 本週 TAVI 相關文獻
3. 🔧 **TEER Section** — MitraClip / PASCAL 進展
4. 📚 **Honorable Mentions** — 其他值得讀
5. 🔬 **Case Reports** — 結構介入救援 × 5
6. 📖 **參考文獻 + 縮寫對照**

> EuroIntervention 連續第二週無新 issue（PubMed 0 筆）

---

# ⭐ Top 5 Picks

| 試驗 | 期刊 | 方向 | 關鍵數字 |
|------|------|------|----------|
| **A-CLOSE** | *NEJM* | 💡 | NACE 非劣；缺血 HR 2.33／出血 HR 0.43 |
| **OnScene**（院前 ECPR） | *NEJM* | ✅* | 存活 40% vs 20%（OR 2.72，非隨機） |
| **IRIS-MAIN**（左主幹 PCI vs CABG） | *Lancet* | 💡 | 10 年死亡 HR 1.00（P=0.99） |
| **SYNCHRONIZE-2**（survodutide） | *NEJM* | ✅ | 體重 −9.8% vs −3.9% |
| **ABC-FFR** | *Circ Interv* | ❌ | 鄰近病灶 FFR 僅降 0.01，無臨床意義 |

> \*OnScene 為**非隨機**；隨機的 INCEPTION 為中性

---

<!-- _class: divider -->
# Pick #1
## A-CLOSE
### 高缺血風險 DES 後：clopidogrel 單藥 vs 延長 DAPT

---

# A-CLOSE — 設計

## [Lee SJ, et al. *N Engl J Med* 2026;395(22):2213-2224](https://doi.org/10.1056/NEJMoa2608533)

- 南韓、開放標籤、**非劣性 RCT**，n=**3,203**
- DES 植入滿 12 個月、具高缺血風險臨床／病灶特徵
- **clopidogrel 單藥 vs 延長 DAPT（clopidogrel＋aspirin）**
- 主要終點：24 個月 **NACE**（死亡＋MI＋支架血栓＋中風＋BARC 2/3/5 出血）；非劣界值 2.3 個百分點

<div class="qr"><img src="data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAMYAAADGAQAAAACh4MLwAAABOUlEQVR42u1YsQ3DMAwT6gN8Ul73ST1AgEpRUrZ26FBwqBEEcb0QpETRtXiz3P4nH0+ehrUibAfeviP3dvnD3q1fnQDbBYxEdZxbfOMtgg0srUGIj/W0JYYtdTSTxGZuoO5k1Slhi5YyeStlZeqNfUps9Qj1aS1qSlnHXVTqzVpHYJutCjY42w4WG3rhGBHK1Bt9g8Dae0V4o2/UqHKOraZRBBsbk8520VKOTL3RaZO3bNIboYiHZP2zBYAQpLlOn0LB0jEbNhrYVtEU6ahk9aFOyd/Cm7EWV2fWr7bfBFaC6vDGUWV8rgrnMvU2sS1oIxwTajnEKlsOPKH8NpPLe7aGUu5NPJWU6hetu0zFpIolWthuZU9Vndb9NGP5xJKtVG9xUs3pBZ15WvcsRrgTdDmZHPL/v+qLkxc9UNgtmZJXjwAAAABJRU5ErkJggg=="><br>📱 Scan DOI</div>

---

<!-- _class: bignum -->
# 非劣，但各有代價

## NACE 5.0% vs 5.1%（P<sub>noninf</sub>=0.001）✅

**缺血硬終點** HR **2.33**（1.47–3.69）→ 單藥較差
**出血 BARC 2/3/5** HR **0.43**（0.27–0.67）→ 單藥較少

---

# A-CLOSE — 臨床啟示

> **「非劣」是因為缺血↑與出血↓在複合終點裡互相抵消。**

- 缺血驅動（複雜 PCI、支架血栓史）→ **保留延長 DAPT**
- 出血驅動（高齡、貧血、出血史）→ **clopidogrel 單藥合理**
- **別把「非劣」讀成「一樣安全」** — de-escalation 不能對高缺血風險者一體適用

---

<!-- _class: divider -->
# Pick #2
## OnScene
### 院前葉克膜心肺復甦治難治性 OHCA

---

# OnScene — 設計與結果

## [Reis Miranda D, et al. *N Engl J Med* 2026;395(22):2189-2200](https://doi.org/10.1056/NEJMoa2602919)

- 荷蘭全國、**非隨機**；直升機 (HEMS) 帶 ECMO vs 不帶
- 對象：**≤50 歲**難治性院外心跳停止（介入 144／傳統 87）

| 終點 | 介入 | 傳統 | 效應 |
|------|------|------|------|
| 存活出院 | **40%** | 20% | OR 2.72（1.59–4.66） |
| 6 個月良好神經 | **36%** | 13% | OR 4.22（2.82–6.32） |

<div class="qr"><img src="data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAMYAAADGAQAAAACh4MLwAAABPklEQVR42u1YwQ3DIBA7lQEYidVvJAZAoj6bpK/20UflR1GEQvhYxvYdif1mrPjvfNyZgdH21rx6vUSM9Yh341c7wDaAEajaHItLvGM2wQaWGufohbDNaGbY6kAjLLHpcJPUGWErvc2gM0Las9EbfTrH/Rj5VIOoECCvdHHRG5ItCxjO9yxdsEFmZCzphcSB+uitNAZ7EtjJXhPeUK06HApIKZMCIWh0wUaBqTQo5Wz0JiMkqBOHbRrprSwAO4QyJJePT/fBU91R3+vqlHz0Bv2z1h/qrPSmcGtXvvnU+nWF22GvltumD0m14greUl33qVlVF+qpfKsmxK4PoWFveEb9G6vVUvGa4aS30/eq49UXq/sCSRONo3lhG5Qc2ySqzu2eRWsky8S2u9dfXrDJN92ziKcOdBvp7f+/6pudJ9WX62hu465JAAAAAElFTkSuQmCC"><br>📱 Scan DOI</div>

---

# OnScene — 臨床啟示

> 訊號強（存活翻倍、low-flow 由 ~77→~45 分鐘），但**非隨機＋高度篩選**。

- 支持成熟系統下推動**院前 ECPR 的可行性**
- 但唯一隨機證據（院內啟動的 **INCEPTION**）為**中性**
- 尚非「隨機證據」等級的實踐改變 — 看數字先問「隨機還是觀察」

---

<!-- _class: divider -->
# Pick #3
## IRIS-MAIN
### 左主幹 PCI（DES）vs CABG 十年存活

---

# IRIS-MAIN — 設計與結果

## [Wee SB, et al. *Lancet* 2026;408(10570):2311-2323](https://doi.org/10.1016/S0140-6736(26)02104-5)

- 亞洲 5 國 **46 院**前瞻登錄；target trial emulation＋overlap weighting
- 無保護左主幹，血運重建 **5,379 人**（PCI-DES 3,836／CABG 1,543），中位追蹤 **10 年**

| 終點 | PCI | CABG | HR |
|------|-----|------|-----|
| 10 年全因死亡 | 24.0% | 22.9% | **1.00（0.87–1.14），P=0.99** |

<div class="qr"><img src="data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAN4AAADeAQAAAAB6HIMaAAABkUlEQVR42u2YQW4DMQwDhfoB+yR/3U/aBxhQRFJOemkuLVAesjCCxHuZCDRFK/LnZ8fn5e9e3lHPyNU794wrsRVzf8Wb5z9eFu0sxqLdhYdV5PUT2J60Vcahkl6rsOv7uGM405YoiJpAtactwq4q9OBMC93esXmySgwor69u6QktgF6+nvB8Wq7whLY3R1qdLH0Jqje2zp0lbdBmu86FWtItZk9a4gGYfgsZkzZdaQsPwNc6eqAMTDsvtcrOCwcLlTpcadFzN5WgplDMTA6mSki5FrBXt2CI2fWUnbM21NQUGFxrO/IIlbagnGBbW+oWzNQAvDeZcGxzQhzOrjM8LV09Ae2g8PBJ8nYJy1TDixiiF/sCgNkmbE9ZPjsChTH1FzxrS61OhsT2W/mDab6VX3EpJ+zwdTA1BTntPi7hmsazywsx9J23w4PtvUwRUTLuq0Q6z2qqmHl3F0su43lCKIT39YH7xrOa7l+vqZ1t5w1VVcM6BXJv3X6bL3HH+BZJT2CYWZosdY9wntV85vF//PIBXSCXpLGW/qAAAAAASUVORK5CYII="><br>📱 Scan DOI</div>

---

# IRIS-MAIN — 臨床啟示

> **「沒測到差異」≠「等效」** — 觀察性資料，CI 未排除任一方優劣。

- 在「兩種策略都適合」的左主幹病人，十年存活無可偵測差異
- 回到 **Heart Team 共享決策**：SYNTAX、糖尿病、再血運重建風險、病人偏好
- 隨刊配套 PCI/CABG 策略評論

---

<!-- _class: divider -->
# Pick #4
## SYNCHRONIZE-2
### survodutide（glucagon/GLP-1 雙促效劑）治肥胖＋T2DM

---

# SYNCHRONIZE-2 — 設計與結果

## [Wharton S, et al. *N Engl J Med* 2026;395(22):2225-2239](https://doi.org/10.1056/NEJMoa2607219)

- 多國、雙盲、第三期 RCT，n=**752**；BMI ≥27＋第二型糖尿病
- 每週皮下 survodutide 3.6／6.0 mg vs 安慰劑，追蹤 76 週

| 終點 | 3.6 mg | 6.0 mg | 安慰劑 |
|------|--------|--------|--------|
| 體重變化 | −8.2% | **−9.8%** | −3.9% |
| 減重 ≥5% | 57.6% | 64.5% | 35.1% |
| HbA1c | −0.9 | −0.8 | −0.2 |

<div class="qr"><img src="data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAMYAAADGAQAAAACh4MLwAAABRElEQVR42u1YMQ4DMQhDzQPypHw9T8oDkCjG3G3XoUPloVGGRFksAzbE4mG5/V8+vhzLNc4aeT15Xbjb8pc9rV+9AEyCGse4fUaBVMGWLI1DAvs8pLBFGBjbozmU4g3wgFCMtyhUbus+y+TbVafXFqrTXttm7mKP6qIRU78IdGDrDFSphbkpcR3NVJIZIjFljoG3CmiJiUhMiar2TH1LDreOLwTKE+fElimXvKlgg6AlpI3LbGPV0RAaARAmJIBcKr5QpGXKtR3MYHXoaC+SDU2IkTod7b1L1UrZSvFUNKQapDas6pd0NKRSrmNaRg+VU+HNWJtB6oxiItSHgL2gn/Ks1L9B4pJA5+ygU6dsQmbcFuamNS9U4oXfTZ3SDAgvyAotGkNsBmST6ZVyWnN9bE407a1acxb7t6hebqnU6f+/6puXN6iHyxC+YvcuAAAAAElFTkSuQmCC"><br>📱 Scan DOI</div>

---

# SYNCHRONIZE-2 — 臨床啟示

> glucagon/GLP-1 **雙促效劑**的減重新成員，糖尿病共病肥胖者顯著優於安慰劑。

- 腸胃副作用 ~78%（多為輕中度、暫時性）
- 心臟科意義在**代謝共病管理**（肥胖→HFpEF／AF／CAD）
- ⚠️ **本試驗未測心血管終點** — CV 益處待專門 outcome trial

---

<!-- _class: divider -->
# Pick #5
## ABC-FFR
### 血運重建對鄰近平行病灶 FFR 的影響

---

# ABC-FFR — 設計與結果

## [Altstidl JM, et al. *Circ Cardiovasc Interv* 2026](https://doi.org/10.1161/CIRCINTERVENTIONS.126.017309)

- 多中心前瞻，160 人、**170 個鄰近平行病灶**
- 打完 index 病灶後，立即重測鄰近病灶 FFR

| 項目 | 數值 |
|------|------|
| 鄰近病灶 FFR | 0.85 → **0.84**（降 0.01，P<0.001） |
| 重新分類 | 僅 **11.2%** |

<div class="qr"><img src="data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAN4AAADeAQAAAAB6HIMaAAABfUlEQVR42u1YwW1FIQyLygAZidUZ6Q0QKY2d0PbSXqqqPnyEUB5crDzjOFh+P8Jeh787fKzGyoPAsdY2tmzHm/0w/uOw0O6CtwA1K65g1Wci1kRbaVy1etasJIcD/NJGuyZAktXR4u8fBieIWRZtEmrYvWXPFuYtNeHZX6euJvRgPsNmHXnTVbDdgtAXDYGLoq1khh/mudmbpIcob5sG1oCfEQTR3LLmhs8K3hK2qIKBq8ZCVlWMhQw+gfTQREuQEFvwgVCRXlm0QFhx3KJGPqToLaOTIXU3J3Z0fcIoLW8Z0dIq6FZeKu1u5OTDkVWwMQbAaRO4LhPWx69nYntHt/L6aQLEla8WXlFXw7muy20+LFUPRoGdOcRwXQ/W/hYVrcnQt0w0t2hw4BIxpikTdjXTO9A6dsM7NNbty+Z9xm56tzJv28lkN+aQXPX3hCBXmxL0DKn9+pHjb71VVzm3p5XBoF3SaPMmNj+fFExaE/rZ1kfKTLaWvZ7c/+rwHTjcgnpfm1wLAAAAAElFTkSuQmCC"><br>📱 Scan DOI</div>

---

# ABC-FFR — 臨床啟示

> 「串聯效應」真實存在，但幅度太小，**不具臨床意義**。

- 可放心沿用 index PCI **之前**對鄰近病灶測得的 FFR
- 不必為了「打完一處要重測另一處」而改變決策
- 統計顯著（P<0.001）但臨床不顯著的經典範例

---

<!-- _class: divider -->
# 🫀 TAVI Section
## 本週 TAVI 相關文獻
### Drake 主要臨床方向

---

# TAVI #1 — 第二個 Perclose 放鞘前或鞘後？

## [Bianchini F, et al. *J Invasive Cardiol* 2026](https://doi.org/10.25270/jic/26.00287)

- TAVIKOD 單中心 before-and-after，**1,432 例**傾向配對
- 第二個 Perclose **鞘後 (post-sheath) vs 鞘前**：VARC-3 入路複合 **18.1% vs 36.2%**（OR 0.37）
- 差異主要來自較少補第三針（8.7% vs 27.7%）；血管傷害本身無差（OR 0.93）

> 流程優化（少用第三個縫合器），非安全性突破；post hoc、觀察性

<div class="qr"><img src="data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAMYAAADGAQAAAACh4MLwAAABRklEQVR42u1YsY3EMAwT3gN4JK/ukTyAAL0oyrnqrvjiweKMAHHghqBMUorFm+X2Pfl4cizXOCti5z7Owrct/7F3679OACYxJjaf+d5ua+T7qGBLlhLbiJ2bwgkahbAVVzb3EMSGWwfqvPY62FDHCBS0UCndt9bp8wjp9C58zLB53UWjpn4J9LmfGyjCG4z3dHGBylKwGrzB1mwgIgz2CyeBNES04OTqlrXCS8VDYG4MrCwl5SCCDX5L9gy5AIvTyXqAgffOTXiMV5VcOGRvUQjdlqjotFsRGkjJIWR4Ax5W066NqNw3WlwHBLoRnay/ecqaGrs4Ge9tukbvTSazahV7pI57pf7NmAjsgYV0WoY2al5o2ZrYvAAbiVdTp4QNdUSerlCbT3vKR4/ktrTmehhIQcKV05kBW6eUAEWhotPv/6q/nPwC9uvJaXMotBwAAAAASUVORK5CYII="><br>📱 Scan DOI</div>

---

# TAVI #2 — 傳導系統解剖 CT mapping（1,323 例）

## [Tretter JT, et al. *Heart Rhythm* 2026](https://doi.org/10.1016/j.hrthm.2026.11.044)

- 1,398 例心臟 CT 量化 His–左束支軸的大小、方位與透視角度變異
- **方位解釋 60% 變異**；最佳透視角度差 38°–44°，僅 54–58% 落在共用框內
- 人口學最多解釋 16.6%

> **每兩人就約一人落在「群體平均」導引框外** → 支持病人專屬影像導航以降 TAVR 傳導障礙、優化 CSP

<div class="qr"><img src="data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAN4AAADeAQAAAAB6HIMaAAABjUlEQVR42u1YQW4EIQyLygN4El/Pk+YBkWhsw6qX9tJK9WHRaDQLF8vrOA6xv18V78PfHT7Razz9rIi1n9Xb2IpVH/HD+o/DEDxAnTl27t3v3U/ve6JtGgWPULPmFtXOaKmHRWEse7RJFePDHO2mUKu5xUf2jrFu5Qnr6+PrCXcd3TbJ89qbI9okVNQXPAHchjRsWmUkk5YLkPj5QMOe3NK+0B2IGUoeLDTPKmuE8C513kY+s8LYb+cW1KIVwHInas1TCcA582URUoVplZ0kk4TNBtEO7MstnLZEJgNDxbEyW08gpbRcvotB15RbETuBWZY7nLmVIRAnbAGiTVsHQzBgkrnhFs3XNtWouFBfMy/JYZsT8KdfVeij2NRslaAkwxgGv9WOK7fwW7SJ51ItSVimmhMaBTvu4ODay7DUbWFfyTaxhvVcJtGeOcI4356Zl1P5Gdh9Z4d7+1HMNvtcgERNZ7R5BvN5YoP5zdIL8GCPKO87xtctjczBdorUyFCMXtQtJx1nv33fx//94Sf434iqjDzZzwAAAABJRU5ErkJggg=="><br>📱 Scan DOI</div>

---

# TAVI #3 — 「恢復生理性血流」新指標（綜述）

## [Maznyczka A, et al. *JACC Adv* 2026;6(1 Pt 2):103577](https://doi.org/10.1016/j.jacadv.2026.103577)

- TAVR/SAVR 雖降壓差，異常血流可能持續 → 限制後負荷卸載與 LV 逆重塑
- **4D-flow CMR** 可量化主動脈血流；「近正常血流恢復」成為人工瓣表現新興指標
- 已有臨床試驗用它比較瓣膜平台

> 未來比較 TAVR 瓣膜：除壓差、PVL 外，**血流型態**可能成新戰場（需標準化與預後門檻）

<div class="qr"><img src="data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAN4AAADeAQAAAAB6HIMaAAABhklEQVR42u1YQWoEMQwTnQfkSfl6njQPCLi25El7aS+lVIUNw65JLsLIsmzE12fj9fizxxt5rhtXrI25x8KIusr4Dd+cv3hMtDNRX/rueT1x3nuizTQmPGZ4VoZHVKq90YoJGfwDtAUPydjGbIy2eFtVpqzOIHtdeYtm7KfPVxOOmA0qGJC/feOIdtXfWMWBWMptAXblbdJ1o3tExdkdCN6Tt1VcLKvMbZXYDRWaKxOq4RIw1B3CVsHqlDfYVAYSI8sNYay31IFVajaq6NrhmPJ2qazE3tMpXDsvyNhqu1IGkMa2CkYdgGT2BJ5MeOQrxIqE6qy3zdVKadVXhAC76u1IhNW/9qNjzq4GNIqgzHI0iw6MebvpbThCOvvbKeGq+hofPsFWb6UDVycZxzaYdofRA2/5mQPYeXa4QSv+2HJ5cuu5DKwvsWLaMkEzr1RLaMN9n9AyK59AiQhntGIsJXcZ8/bZ1XCC0CDp7BjF29N/mWS4oqUmaK0UvVnCcJ0dXiv333p8B+orh0v355XHAAAAAElFTkSuQmCC"><br>📱 Scan DOI</div>

---

<!-- _class: divider -->
# 🔧 TEER Section
## MitraClip × PASCAL 進展
### Drake 的 TEER 操作面向

---

# TEER #1 — OCEAN-Mitral：殘餘 MR「病因專屬」5 年預後

## [Amaki M, et al. *Circ Cardiovasc Interv* 2026](https://doi.org/10.1161/CIRCINTERVENTIONS.126.017185)

- 前瞻多中心（日本），n=**915**，追蹤 5 年
- 殘餘 **MR ≤1+ 整體 HR 0.60**（0.52–0.70）；效益隨病因不同（P<sub>interaction</sub>=0.019）
- 即使在達成「≤2+ 成功」者，**≤1+ 仍優於剛好 2+**（HR 0.63）

> **「≤2+ 就算成功」太粗** — 盡量做到 ≤1+，尤其 DMR / AFMR；VFMR 效益被心室病變稀釋

<div class="qr"><img src="data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAN4AAADeAQAAAAB6HIMaAAABjUlEQVR42u2YXWrFIBSED3UBLsmtu6QsQLDzY8J9aV9K6RSuhGDiy3AYvzNa++ux6r34s8WrMNreVWPh6bP65i/MP+qb8ReLUDugum2KhNp2jcbPjf+ZaksiWdJO2Qvvq1q02uMXVPU/qKVgTlBbiY9Vy5LyPSGVn7Juqm/FhGu8PrlM8IDmznrCA3DCwVuob8vUghOe2rZUtRRWKCkHgLCIMuE30rcWTIUWLyCEqhWyFk1bxgKaby7BHsAqKhBcnYJDdxkYez/HsWTCTCUYywht3GI1DhnUfzN3GUMCnUAO0Lp3hswk2OombS3bQA0iNSeUA5iQC3BNv1MJ5qAo93ZPWOFY3p79dTc19+LUXiZenYar05l4u4LVuv8u5QQXPDiNo7az3Wn8wCG3ttu8fVyx3SCiz7xT552t6DiSCebjGHVas/kQey5jEnuNZCPZtycxaq+5+Yb71iWVJe4jT/BdjXeWEsJ0sElWy2LyYqHc1GJP6CfVKDouJdtg3/qu5i6pfZudGN/38b+w+AlGaY35wIdBBAAAAABJRU5ErkJggg=="><br>📱 Scan DOI</div>

---

# TEER #2 — 失敗 M-TEER 後的 subvalvular spacer

## [Harb SC, et al. *JACC Cardiovasc Interv* 2026](https://doi.org/10.1016/j.jcin.2026.09.023)

- Cleveland Clinic：M-TEER 失敗（殘餘／復發功能性 MR）後
- 用 **MITRIA subvalvular space spacer** 做新式經導管二尖瓣修補的概念與早期經驗

> M-TEER 失敗後補救選項有限；subvalvular spacer 提供「不犧牲未來 TMVR landing zone」的新路徑，值得關注後續試驗

<div class="qr"><img src="data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAMYAAADGAQAAAACh4MLwAAABRklEQVR42u1YyQ3DMAwj6gE8Ulb3SBlAgCqKTn4p0E/BRwUjaOoPoYOkgnyIwP/m482JipE5+HbU4Xv9eOEpfnVT2I4ksDVOAqtngaw/TbBVlpi0WWcxgSeGGTZMFfnww7ZYx8nKWmHLXUdgLuXQpt96Ts/jPkZzumNFV3bc7OJR024zsOVYTcR0wgaIPZTAPRce/aY2EzAQZD1d8lYFDcrWkmzVILhg68AWhX3CRU/ZbNX/aDFt5bKZBQl9Et7Nwzb8VlOJTXFziYrDpt+a3FJKKpxO2Db9KoeYPvzWXpfjsC7Fz7DR0yYNSLBSJsTGk6NtG0vZ8LYN9vEh3WZSUrlNI//WJkQbzWZgK9/bSauMpQ/33ntWb6YC5uPfpKSjOy24MsDHI2nPutxvptueVTaJGw2aTGw069qzRHQBL63/f6/6/uYN9s/vGcYI7W0AAAAASUVORK5CYII="><br>📱 Scan DOI</div>

---

# TEER #3 — 基線白蛋白與 M-TEER 長期預後

## [Kobari Y, et al. *Open Heart* 2026;13(2):e004617](https://doi.org/10.1136/openhrt-2026-004617)

- 同一 OCEAN-Mitral 登錄；聚焦**基線低白蛋白**與術後長期死亡／心衰住院
- 白蛋白 = 營養＋全身發炎／鬱血的綜合指標

> M-TEER 病例選擇除了看 MR 與左心，**營養狀態**也要放進風險評估（呼應「不能只看 MR 降幅」）

<div class="qr"><img src="data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAN4AAADeAQAAAAB6HIMaAAABhklEQVR42u1YsW0EMQwT4gE8klf3SBrAgCJS8uWbpEmAsHjDxd25IXg0Kcni+3Xsffi7Q7dcI/aZe/iK3BH4ZOt82A/rPw6t4AFtwkvYvrDzk4uiTRoTLZ7JKsA7YOuiTXiAuigJebSxc5eGw5cy2vr1SemBDDZlLKtbekJdrrt1PaEWvetAEsnwantTRJuKDYp2pRgMelg2tyhasAo9jBe0bb+iaCHUzDKrXRbhorodN87CW7dpDrLcDtpCcntoBfRe2Vv2dbNyD77WF1G0t05AQBTOKaxb1gbJJ5NikeEt67fXuAwCnlGAQbIqt+VjXS3MGxaSdQKsYEbzzGdl3da1QjrQwYKlo6rfgkwqdj81g7DfbrpBFwl281dWtyxprAVQSYHeR9Zvn/r2edXVbXFLARSx1rkm3Du0Vmf0DES5L6tqwV+rMuVZTVQudF8GeUjPE6iHDjVkhDTaqN78EG0NxJQnSzeFOW8U7nS6NavyhtFQxivsCT2ss6uEcOFZzXse//eHn/+Vh4GMHeXcAAAAAElFTkSuQmCC"><br>📱 Scan DOI</div>

---

<!-- _class: divider -->
# 📚 Honorable Mentions
## 其他值得一讀

---

# 其他值得一讀（1/2）

| 研究 | 期刊 | 重點 | 連結 |
|------|------|------|------|
| **IN-HF 30 年心衰趨勢** | *EHJ* | CV 死亡逐年↓（AAPC −2.42%），GDMT 普及；非心衰住院↑ | [DOI](https://doi.org/10.1093/eurheartj/ehag888)｜[PMID](https://pubmed.ncbi.nlm.nih.gov/43131110/) |
| **重症心臟學進階訓練聲明 2026** | *Circulation/JACC* | ACC/AHA/HFSA/SCAI 定義 critical care cardiology 能力架構 | [DOI](https://doi.org/10.1161/CIR.0000000000001497)｜[PMID](https://pubmed.ncbi.nlm.nih.gov/43131319/) |
| **無脂體重與心代謝（MR）** | *EHJ* | n≈180 萬：高 FFM→中風 OR 0.79–0.84、T2DM 0.81–0.83 | [DOI](https://doi.org/10.1093/eurheartj/ehag891)｜[PMID](https://pubmed.ncbi.nlm.nih.gov/43131128/) |

---

# 其他值得一讀（2/2）

| 研究 | 期刊 | 重點 | 連結 |
|------|------|------|------|
| **Fellowship of the Ring** | *JACC Clin EP* | LV 環狀瘢痕：臨床／影像預測因子＋基因型細分 SCD 風險 | [DOI](https://doi.org/10.1016/j.jacep.2026.10.023)｜[PMID](https://pubmed.ncbi.nlm.nih.gov/43137520/) |
| **中隔瘢痕 × LBBAP** | *Circ Arrhythm EP* | 有中隔瘢痕者 CSP 反應差（54.5% vs 77.0%）、事件多 | [DOI](https://doi.org/10.1161/CIRCEP.125.014367)｜[PMID](https://pubmed.ncbi.nlm.nih.gov/43134131/) |
| **Teclistamab 後 MACE** | *JACC Adv* | 279 例骨髓瘤：20 個月 MACE 9.0%（心臟腫瘤學監測） | [DOI](https://doi.org/10.1016/j.jacadv.2026.103595)｜[PMID](https://pubmed.ncbi.nlm.nih.gov/43131967/) |
| **PAH 試驗資格與存活** | *Circulation* | 試驗資格與存活相關、與其他反應無關；外推要小心 | [DOI](https://doi.org/10.1161/CIRCULATIONAHA.126.081089)｜[PMID](https://pubmed.ncbi.nlm.nih.gov/43117741/) |

---

<!-- _class: divider -->
# 🔬 Case Reports
## 結構介入困難生理與併發症救援
### JACC Case Reports × 5

---

# Case #1 — 清醒 VA-ECMO 支撐 TAVR、同次拔管

## [Stolz J, et al. *JACC Case Rep* 2026:111766](https://doi.org/10.1016/j.jaccas.2026.111766)

- 66 歲結構性休克，LVEF **12%**、平均壓差 87.6 mmHg、RV 功能降低＋重度 TR
- **計畫性 VA-ECMO 於擴張前上機、不插管、術畢同次拔除**；數週後心功能／肺壓改善

> 對 LVEF 極低＋右心受損、無法耐受快速起搏的極高風險 AS：生理導向的短時 ECMO 支撐策略

<div class="qr"><img src="data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAN4AAADeAQAAAAB6HIMaAAABiUlEQVR42u1YQY4DIQyLlgfwJL7Ok3gAEo3tjKZ72F6qan0oqlqmXCyPYyfE+Xvt+B6+d7giV1vR8DR2n9EP/sr9T7xY/3GYaEeiboA+c9+4x+MyRZs0iliinbsfUO2NVoDx7Y821ZuKDXLLR1u00K3g9VKssW7lCeP54+sJ90J97QiUm+zNEe3ET59UwhS38gdPbhEKUbUGejMdBN6S23z7cDCUGwNiyXg9lQAm6QaT+Zv7xOzrYJBBB8OHrO5r7+lgFMNgOigjQhnhiTaxoaxKundSeCqBVgATKGKZwqZVRhoDoVC6TbaN/XayK2CokWRp2NZvL62SXj4SsKkSElg1CZREW+Hc1VQrzomMo1n1NrZVVllGhjVK2M5ljW1YiZaGdpz9VoV26ANSrLHfRr/zSz4W7CF9Zwf6reKsOkbvuUzD76mZd9gqoVjlYsWN43+fwPpSnwCLsM0yvvrNCQJtWJ/Guv19V8NB0rljVFcTXRHMzlwXpLaeoMs6jQ90YFPdfq/cP3X4ANnni7mRIv4RAAAAAElFTkSuQmCC"><br>📱 Scan DOI</div>

---

# Case #2 — TAVR-in-SAVR 退化：移除雙瓣＋再次 SAVR

## [Torres Meza D, et al. *JACC Case Rep* 2026:111555](https://doi.org/10.1016/j.jaccas.2026.111555)

- 67 歲：2016 SAVR（Magna）→ 2021 ViV-TAVR（Evolut PRO+）→ 2025 嚴重人工瓣狹窄
- **移除兩個舊瓣＋再次 SAVR**（Inspiris Resilia）；術後完全房室阻斷需節律器

> TAVR explant 風險極高；**選第一個瓣時就要規劃一生再介入路徑 (lifetime management)**

<div class="qr"><img src="data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAN4AAADeAQAAAAB6HIMaAAABi0lEQVR42u1YsQ3DMAwz2gNykl/3ST7AgCqSctqlXYqiHGJkSOKFoCmKVov3a7Vr87vN2XLdY+CZPWZvR+BX6+vWPqx/bCbanqiJNkF2Is/PyP+eaBPkfRa9QYbx6Yw2RXHkM8CzP9rZdfqQa7NGe/IJ3Sa9G7klWnrC7K+Pryfslaymbllu294c0fLoZ9lCI+ClurNESzIH6wvCoDMkbE+0MK7NKkhOKwPhntxmlcFpQ67L7kAxe3oCNSBuCTtrLSBdTyXQb1OxoJdigICPYesJi02BPjCoW8nYtsqCVpDc6gXasK0ytoZgPKAGtjOYcruFCkonXddXCSeZsIVqE3QG08SodsCGS3MYEoanbllWgBqMCso2rlXGcy+ShwIk7xGmVRaK4tXFunuq4e1GMigNGPutruT4QHHpNuGKVgtpAepVaJRR+N7LKoM95wm2nqBZzRnLg9x6z2qq4a5tYtZog62WsDm1s9VtoZWDBac0xolRsxp03h1yaqTg7AkUbaj5Gt8ir5H7jzYfOZ6ollDwmT8AAAAASUVORK5CYII="><br>📱 Scan DOI</div>

---

# Case #3 — SPARC：TTVR 前把跨三尖瓣導線移位到交界

## [SPARC. *JACC Case Rep* 2026:111632](https://doi.org/10.1016/j.jaccas.2026.111632)

- 80 歲，先前 M-TEER＋CRT，嚴重 TR 接受 **EVOQUE TTVR**
- 右室導線 slack 不足 → **右鎖骨下 pigtail 輔助把導線重新定位到交界**，保全導線完成置換

> 跨三尖瓣節律導線是 TTVR 機械性難題；導線保全策略讓合併 CIED 者仍能安全 TTVR

<div class="qr"><img src="data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAN4AAADeAQAAAAB6HIMaAAABkklEQVR42u1YwW0DMQwzegN4JK+ukTyAAVUk5aCf9tMC5SOGEVzsPBgdRVEa+f064335u8s9aj27fhUPDtaZiaN6+Bg/rP+4LLSrUBfOgleA+Q9Wfa1zT7SF89nYYyK82Lui7Yx2iAD1mUDujVZkAOB1hjXa1Ku/WSYau/JWmrC+bl9N0CqQEIRQorW8OaKNM0N0FWNPnRZmVyYUWsY2ny2lLbQsE5ZoWRpI4Ik4P2DysuXtEWbuej5Xfj3RDvAWb7/2TbRwzTIQlRrLXJtQBoqYa5aRpSq4eTXBlQmIJO2ilDZECVO0W9SlUdyr1QwPaVvLXiCpBnGMmdC2lsamywTNua1jlDLA38Lihm8t64Ibqg7wY92xLVcmtK29PVq09nr6W/IWnU4lF72u5NfWMbIp68CiEAO2aZbJKEpvs9lrrbd58+swqigZ1n3ZYOcb7clpeo173iUdUI+DwA7recJRL4YS3OfOkyVlVooStq7mFVvVNfqxtJ/VJKd2GDPuW3xtNSGvDWsmDGu9fc/j//7yE2agjkGF7NWZAAAAAElFTkSuQmCC"><br>📱 Scan DOI</div>

---

# Case #4 — 二尖瓣手術後早期支架斷裂（LCx 損傷）

## [*JACC Case Rep* 2026:111757](https://doi.org/10.1016/j.jaccas.2026.111757)

- 63 歲二尖瓣置換術中血流不穩 → 冠狀動脈攝影見**左迴旋支阻塞**，置 DES
- 兩天後再缺血，OCT 見**支架嚴重扭折與斷裂**（手術牽張所致）

> 二尖瓣手術可壓迫／牽張鄰近 LCx；瓣膜術後不明血流不穩要想到迴旋支損傷，此處支架有被折斷風險

<div class="qr"><img src="data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAN4AAADeAQAAAAB6HIMaAAABiklEQVR42u1YwW3EMAwT6gEyklf3SBnAgCqSiq+f9lMU5eOMIHDsD6FQFKXI79eO9+XvLu+oNTJHrh1zXyuuxFHtP+KH9R+XhXYW6nGfT+As8HXuiRbw6n2tfeVGYOszhjNaBlObAuyPtvZF2kMMW7SAh5AyyzrjbHlLTbjn18dXE3qtekrESr5e8uaIthAuMaHivB/8BdsztqSrdCxaxAq/a5YVAQ5OkUHnnrEd5C3KGQtEsP5u2yxTITsFF3vb2C76mZDSEjMj7Jtlob8vpZUgDE8FE0JZLxTcEIFN0WbrAJwtyLAY5PCN7QUyDOYX7A3ROmsC7QEQsgQj10yzrDzYrTfMmAoZdczUJ7DNATwhfw5NHWO2wK5WWue+LPNUW+KEJTP2t7I0q4sClSFlclwVTMFsFy4aO/cOEli4BRhdkjl9+7Juds48YdoygS355N9n48PYms8TBq2j3GOQD8aTpeCIZnabduX2RisnJti+jvHhLYiqplL2xnlWc9xC76etG3+P3P/m8hNDZ4wKC6C1ywAAAABJRU5ErkJggg=="><br>📱 Scan DOI</div>

---

# Case #5 — 逆流之外看血流動力學：選 LVAD 而非 M-TEER

## [*JACC Case Rep* 2026:111762](https://doi.org/10.1016/j.jaccas.2026.111762)

- 60 歲晚期心衰、**中度**次發性 MR，但重度混合型肺高壓 (CpcPH)：PAP 73/35、楔壓 38、CI 1.5、PVR 4.5 WU
- 雖技術上可做 M-TEER，Heart Team 選擇**長效型 LVAD**

> **MR 嚴重度不是唯一決策依據** — 問題在泵衰竭＋固定性肺高壓時，進階心衰治療才對症

<div class="qr"><img src="data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAN4AAADeAQAAAAB6HIMaAAABjklEQVR42u1YMa5DIQyLygE4ElfnSBwAicZ23tNffpeqqocihgId3NRxnMT5f+34Pb73uCJXW/mt2XAxdj+4yg+PeLG+8ZhoR6JOnAkvAfMXjDzmvSfaxJmxzR0d4cXG0RotOBCRNMgbd7QXGUDXsEZ7+Ncz1wBVNHblbeH8u301QYsIk7dKtJI3R7Rz9ym67ko3YvZkAtFCB8BeKW2iZZmw5G0rEcsqBuTMuGHLW+jAojiQBsWHbspbKUAgsAdHJNq0zTIEFho7aWkm7M1yZcIqsYWIEao0wZYJrF/FBwkCNMETLWkQXQVilJpBH46tTyBIUSKkY65MQGAbc+0uEPJjpmjVNdDe0OJO71p2ezCgbdWx2fqEQ4uLzCINUB1s9bY8GIRLPmFQykxjC5CovEcVLXrdmCrYGlHN4xCNFWrj3oH9Dr3ubcmc+zIOPWZJLrXXuee9PZgcji1vNU9QjYheZcJ7slSaQKjWrkax3RE1voM+uM9qtrzNZW9MO51Lu+DELrE17iJ/I/cPPT4BtFCKhyhMICAAAAAASUVORK5CYII="><br>📱 Scan DOI</div>

---

<!-- _class: lead -->
# 💎 Take Home Message

### 1. **A-CLOSE**：高缺血風險降階 NACE 非劣，但缺血↑（HR 2.33）換出血↓（HR 0.43）— 非劣 ≠ 一樣安全
### 2. **OnScene**：院前 ECPR 存活翻倍（OR 2.72）但非隨機；INCEPTION 隨機為中性
### 3. **IRIS-MAIN**：左主幹 PCI vs CABG 十年死亡 HR 1.00（P=0.99）— 沒差異 ≠ 等效，回到 Heart Team
### 4. **SYNCHRONIZE-2**：survodutide 減重 −9.8%，但未測 CV 終點
---

<!-- _class: lead -->
# 💎 Take Home Message（續）

### 5. **ABC-FFR**：串聯 FFR 效應真實但無臨床意義（降 0.01）
### 6. **OCEAN-Mitral**：M-TEER 做到殘餘 ≤1+ 更好（HR 0.60），分病因；失敗後有 subvalvular spacer
### 7. **TAVI**：Perclose 鞘後放減閉合失敗；傳導系統每兩人一人落在群體框外 → 病人專屬導航

---

<!-- _class: ref -->
# 完整參考文獻 (1/2)

**NEJM**
1. Lee SJ, et al. A-CLOSE. [*N Engl J Med* 2026;395(22):2213-2224.](https://doi.org/10.1056/NEJMoa2608533)（PMID 42670964）
2. Reis Miranda D, et al. OnScene — Prehospital ECPR in Refractory OHCA. [*N Engl J Med* 2026;395(22):2189-2200.](https://doi.org/10.1056/NEJMoa2602919)（PMID 43001740）
3. Wharton S, et al. SYNCHRONIZE-2 — Survodutide. [*N Engl J Med* 2026;395(22):2225-2239.](https://doi.org/10.1056/NEJMoa2607219)（PMID 42820639）

**Lancet**
4. Wee SB, et al. IRIS-MAIN. [*Lancet* 2026;408(10570):2311-2323.](https://doi.org/10.1016/S0140-6736(26)02104-5)（PMID 42976899）
5. PCI or CABG for left main (Comment). [*Lancet* 2026.](https://doi.org/10.1016/S0140-6736(26)02200-2)（PMID 42982074）

**EHJ**
6. Maggioni AP, et al. IN-HF 30-year trends. [*Eur Heart J* 2026.](https://doi.org/10.1093/eurheartj/ehag888)（PMID 43131110）
7. Jiang X, et al. Fat-free mass & cardiometabolic health. [*Eur Heart J* 2026.](https://doi.org/10.1093/eurheartj/ehag891)（PMID 43131128）

---

<!-- _class: ref -->
# 完整參考文獻 (2/2)

**JACC / Circulation 系列**
8. Advanced Training Statement on Critical Care Cardiology 2026. [*JACC*](https://doi.org/10.1016/j.jacc.2026.09.003)（PMID 43133829）／[*Circulation*](https://doi.org/10.1161/CIR.0000000000001497)（PMID 43131319）
9. Fellowship of the Ring — LV ring-like scar. [*JACC Clin EP* 2026.](https://doi.org/10.1016/j.jacep.2026.10.023)（PMID 43137520）
10. Teclistamab & MACE. [*JACC Adv* 2026.](https://doi.org/10.1016/j.jacadv.2026.103595)（PMID 43131967）
11. Maznyczka A, et al. Restoring Physiological Flow (Review). [*JACC Adv* 2026.](https://doi.org/10.1016/j.jacadv.2026.103577)（PMID 43131966）
12. Altstidl JM, et al. ABC-FFR. [*Circ Interv* 2026.](https://doi.org/10.1161/CIRCINTERVENTIONS.126.017309)（PMID 43120985）
13. Amaki M, et al. OCEAN-Mitral residual MR. [*Circ Interv* 2026.](https://doi.org/10.1161/CIRCINTERVENTIONS.126.017185)（PMID 43128289）
14. Septal scar & LBBAP. [*Circ Arrhythm EP* 2026.](https://doi.org/10.1161/CIRCEP.125.014367)（PMID 43134131）
15. Harb SC, et al. Subvalvular spacer after failed M-TEER. [*JACC Interv* 2026.](https://doi.org/10.1016/j.jcin.2026.09.023)（PMID 43130536）
16. Kobari Y, et al. Albumin & M-TEER (OCEAN). [*Open Heart* 2026.](https://doi.org/10.1136/openhrt-2026-004617)（PMID 43126647）
17. Bianchini F, et al. Perclose timing in TAVI. [*J Invasive Cardiol* 2026.](https://doi.org/10.25270/jic/26.00287)（PMID 43131283）
18. Tretter JT, et al. Conduction system CT mapping. [*Heart Rhythm* 2026.](https://doi.org/10.1016/j.hrthm.2026.11.044)（PMID 43132203）

---

<!-- _class: ref -->
# 參考文獻 — Case Reports & 外部驗證

**Case Reports（JACC Case Reports）**
19. Stolz J, et al. Awake VA-ECMO TAVR, same-procedure decannulation. [2026:111766.](https://doi.org/10.1016/j.jaccas.2026.111766)（PMID 43130512）
20. Torres Meza D, et al. SVD: explant TAVR-in-SAVR + redo SAVR. [2026:111555.](https://doi.org/10.1016/j.jaccas.2026.111555)（PMID 43137532）
21. SPARC — lead relocation before TTVR. [2026:111632.](https://doi.org/10.1016/j.jaccas.2026.111632)（PMID 43137528）
22. Early stent fracture after MV surgery. [2026:111757.](https://doi.org/10.1016/j.jaccas.2026.111757)（PMID 43137530）
23. Choosing LVAD over M-TEER. [2026:111762.](https://doi.org/10.1016/j.jaccas.2026.111762)（PMID 43130524）

**外部報導（交叉驗證）**
24. PCRonline / ESC 2026. A-CLOSE. https://www.pcronline.com/News/Congress-coverages/ESC/2026/A-CLOSE-clopidogrel-vs-extended-DAPT-after-high-risk-PCI
25. ACC.org. A-CLOSE commentary. 2026.

---

<!-- _class: abbr -->
# 縮寫對照 (1/2)

| 縮寫 | 全名 |
|------|------|
| DAPT | Dual Antiplatelet Therapy 雙重抗血小板治療 |
| NACE | Net Adverse Clinical Events 淨臨床不良事件 |
| MACE | Major Adverse Cardiovascular Events 重大不良心血管事件 |
| DES / PCI / CABG | Drug-Eluting Stent／Percutaneous Coronary Intervention／Coronary Artery Bypass Grafting |
| BARC | Bleeding Academic Research Consortium 出血分級 |
| OHCA / ECPR | Out-of-Hospital Cardiac Arrest／Extracorporeal CPR |
| VA-ECMO / HEMS | Venoarterial ECMO／Helicopter Emergency Medical Services |
| GLP-1 / HbA1c / BMI | Glucagon-Like Peptide-1／Glycated Hemoglobin／Body-Mass Index |
| FFR | Fractional Flow Reserve 血流儲備分數 |
| TAVI / TAVR / SAVR | Transcatheter／Surgical Aortic Valve Replacement |
| ViV / PVL / VARC-3 | Valve-in-Valve／Paravalvular Leak／Valve Academic Research Consortium-3 |
| CSP / LBBAP / CRT / CIED | Conduction System Pacing／Left Bundle Branch Area Pacing／CRT／心臟植入式電子裝置 |

---

<!-- _class: abbr -->
# 縮寫對照 (2/2)

| 縮寫 | 全名 |
|------|------|
| MR / TR | Mitral／Tricuspid Regurgitation 二尖瓣／三尖瓣逆流 |
| TEER / M-TEER / TTVR / TMVR | (Mitral) Transcatheter Edge-to-Edge Repair／Transcatheter Tricuspid／Mitral Valve Replacement |
| DMR / VFMR / AFMR | Degenerative／Ventricular Functional／Atrial Functional MR |
| LVAD | Left Ventricular Assist Device 左心室輔助裝置 |
| CpcPH / PVR / WU | Combined post-&precapillary PH／Pulmonary Vascular Resistance／Wood Units |
| PAH / LVEF | Pulmonary Arterial Hypertension／Left Ventricular Ejection Fraction |
| HFpEF / HFrEF / GDMT | HF preserved／reduced EF／Guideline-Directed Medical Therapy |
| ARNI / SGLT2i | Angiotensin Receptor–Neprilysin Inhibitor／SGLT2 inhibitor |
| CMR / OCT / LCx | Cardiovascular Magnetic Resonance／Optical Coherence Tomography／Left Circumflex |
| FFM / SCD / AAPC | Fat-Free Mass／Sudden Cardiac Death／Average Annual Percent Change |
| AS / CAD / AF / CICU | Aortic Stenosis／Coronary Artery Disease／Atrial Fibrillation／Cardiac ICU |

---

<!-- _class: lead -->
# 謝謝聆聽
## Q & A

**讀書會共筆整理人：謝慕揚 MD, PhD, FESC**
心臟內科｜結構性心臟病介入

> *本文件為讀書會共筆之教學整理，僅供醫療專業同仁臨床教學交流參考。*
