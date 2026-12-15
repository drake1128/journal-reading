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
  section.lead h1 { color: #ffffff; font-size: 2.0em; }
  section.lead h2 { color: #b0c4de; }
  section.lead p, section.lead strong, section.lead a { color: #dfe6e9; }
  section.divider {
    background-color: #0072bc;
    color: white;
    display: flex;
    justify-content: center;
    align-items: center;
  }
  section.divider h1 {
    color: white;
    border-bottom: none;
    font-size: 2.5em;
    text-align: center;
  }
  h1 { color: #ba181b; border-bottom: 3px solid #ba181b; padding-bottom: 0.2em; }
  h2 { color: #0072bc; font-size: 0.85em; }
  h3 { color: #555555; }
  table { font-size: 0.7em; width: 100%; }
  th { background-color: #0072bc; color: white; padding: 6px 10px; }
  td { padding: 4px 10px; }
  tr:nth-child(even) { background-color: #f0f4f8; }
  blockquote {
    border-left: 4px solid #ba181b;
    background-color: #fff5f5;
    padding: 0.5em 1em;
    font-size: 0.85em;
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
  section.small-text { font-size: 0.78em; }
  section.ref { font-size: 0.6em; }
  section.ref h1 { font-size: 1.4em; }
  section.abbr { font-size: 0.55em; }
  section.abbr h1 { font-size: 1.3em; }
  section.abbr table { font-size: 1em; }
footer: '謝慕揚 MD, PhD, FESC | Critical Care Biweekly Review | 2026-12-15'
---

<!-- _class: lead -->

# Critical Care 雙週期刊回顧

## 2026-12-01 ～ 2026-12-15

**謝慕揚 MD, PhD, FESC** | 2026-12-15

涵蓋：ICM、Critical Care、CCM、AJRCCM、Chest、Resuscitation、Lancet Respir Med、Ann Intensive Care、Shock

---

<!-- _class: abbr -->

# 常用縮寫對照（一）

| 縮寫 | 全名 |
|------|------|
| RCT | Randomized Controlled Trial 隨機對照試驗 |
| IPD | Individual Patient Data 個別病人資料 |
| HTE | Heterogeneity of Treatment Effect 治療效應異質性 |
| OR / aOR | (Adjusted) Odds Ratio 校正勝算比 |
| HR / aHR | (Adjusted) Hazard Ratio 校正風險比 |
| RR / aRR | (Adjusted) Risk Ratio 校正風險比值 |
| CI | Confidence Interval 信賴區間 |
| AUC | Area Under the Curve 曲線下面積 |
| PPV / NPV | Positive / Negative Predictive Value 陽性／陰性預測值 |
| SBT | Spontaneous-Breathing Trial 自主呼吸試驗 |
| PSV | Pressure-Support Ventilation 壓力支持通氣 |
| PEEP | Positive End-Expiratory Pressure 吐氣末正壓 |
| ARDS | Acute Respiratory Distress Syndrome 急性呼吸窘迫症候群 |

---

<!-- _class: abbr -->

# 常用縮寫對照（二）

| 縮寫 | 全名 |
|------|------|
| WIPE | Weaning-Induced Pulmonary Edema 脫離誘發肺水腫 |
| DKA | Diabetic Ketoacidosis 糖尿病酮酸中毒 |
| IHCA / OHCA | In-/Out-of-Hospital Cardiac Arrest 院內／院外心跳停止 |
| ROSC | Return of Spontaneous Circulation 自發性循環恢復 |
| AED | Automated External Defibrillator 自動體外去顫器 |
| SSEP | Somatosensory Evoked Potential 體感覺誘發電位 |
| SRC / SIC / SAC | Sepsis-Related / -Induced / -Associated Coagulopathy 敗血症凝血病 |
| CAM-ICU | Confusion Assessment Method for the ICU |
| S-PTD | Stanford Proxy Test for Delirium 史丹佛代理人譫妄測驗 |
| HDU | High-Dependency Unit 高依賴病房 |
| MACE | Major Adverse Cardiovascular Event 主要不良心血管事件 |
| COPD / GOLD | 慢性阻塞性肺病 / Global Initiative for COPD |

---

# 本期 10 大重點 (Key Pearls)（一）

1. **高風險拔管**：初始 SBT 用 **PSV** vs T-piece → 7 天成功短程脫離 66.0% vs 59.7%（p=0.009），再插管率不增加
2. **DKA + Thiamine（DKAT）**：主要終點 24h bicarbonate **無差異（p=0.343）**；ICU LOS 次要縮短，不改常規
3. **ARDS 高 PEEP**：6 RCT IPD（n=3,622）**找不到可推廣次族群**；PaO₂/FiO₂ 門檻受測量時 PEEP 影響
4. **IHCA 急救時間**：整體與存活無關（aRR 1.02），但 **non-shockable 心律**較長急救→較高存活
5. **譫妄篩檢**：CAM-ICU 敏感度僅 **23.6%**、S-PTD **94.5%**（AUC 0.934）

---

# 本期 10 大重點 (Key Pearls)（二）

6. **敗血症凝血病**：診斷當下以 SIC/SAC+lactate 預測持續性凝血病 AUC **0.918**（高風險者 28 天死亡 84.6%）
7. **SSEP 預後**：propofol 下 **N20 保留、N70 多消失** → 中潛時波形受鎮靜混淆
8. **IHCA 地點**：存活 一般病房 39% < HDU 45% < 手術室 56%（手術室 aOR 1.60）
9. **ESICM 立場**：ICU 應常規納入**臨床藥師**（劑量最佳化、TDM、交互作用）
10. **GOLD-1 輕度 COPD**：人數最多卻多未診斷；低症狀者 LAMA 單方起始、全體戒菸＋疫苗

---

<!-- _class: divider -->

# 1. 敗血症、凝血病與 ICU 藥學

---

# 敗血症相關凝血病：診斷當下就能辨識高風險者

## Schmoch T, et al. Crit Care Med 2026 — https://doi.org/10.1097/CCM.0000000000007436 (PMID 43153541)

- Next-GeneSiS 觀察性研究次分析，德國 17 ICU，**n=431**
- SIC 盛行率：發病時 17.4%、72h 15.1%；SAC：29.7%、34.1%
- 以年齡、性別、**lactate + SIC + SAC** 預測「臨床顯著凝血病／72h 凝血病相關死亡」→ AUC **0.918**
- 該終點 28 天死亡率 **84.6%**（遠高於 SIC+ 48.0%、SAC+ 34–53%）

> 過去抗凝試驗常因收案時凝血病已緩解而失敗；本研究提供「找對人、找對時機」的 enrichment 思路。不改現行治療。

---

# ESICM 立場聲明 + Composite Acidosis Score

## ESICM Position Paper — https://doi.org/10.1007/s00134-026-08668-z (PMID 43158837)｜Nguyen TN, et al. Shock — https://doi.org/10.1097/SHK.0000000000002963 (PMID 43117898)

- **ESICM 立場**：重症團隊應常規納入**臨床藥師**；角色含劑量最佳化、TDM、藥物交互作用、依腎／肝與 RRT 調整、抗生素 stewardship → 台灣推動 ICU 臨床藥師的實證依據
- **Composite Acidosis Score (CAS)**（越南 2 中心，n=236 septic shock）：單次 ABG（pH、base excess、anion gap）算出；7 天死亡 AUC 0.697，CAS ≥3 aOR 2.34（p=0.023）
- 在 **lactate 之上增量有限**（AUC 0.754→0.777，p=0.196）；於 lactate 不可得處之價值待前瞻驗證

---

<!-- _class: divider -->

# 2. 機械通氣與呼吸脫離

---

# 高風險病人 SBT：PSV 加速拔管、再插管不增加

## Thille AW, et al. Chest 2026 — https://doi.org/10.1016/j.chest.2026.11.041 (PMID 43154276)

- 兩項 multicenter RCT 的 post-hoc；高風險（>65 歲或心／肺疾病），**n=1,610**
- 主要終點：初始 SBT 後 <24h 拔管且 7 天未再插管／未死亡

| 指標 | PSV | T-piece | 差異 (95% CI) |
|------|:---:|:---:|:---:|
| 7 天成功短程脫離 | **66.0%** | 59.7% | +6.3% (1.6–11.0), p=0.009 |
| <24h 拔管 | 高 | — | +7.4% (3.2–11.5) |
| 7 天再插管 | 15.3% | 14.1% | +1.2% (−2.7–5.3) **NS** |

> 高齡／心肺病人初始 SBT 可優先 PSV（如 8 cmH₂O）；post-hoc 結論，拔管後高風險者仍併用預防性 NIV／HFNC。

---

# ARDS 高 PEEP：找不到可推廣的治療效應異質性

## Smit JM, et al. Am J Respir Crit Care Med 2026 — https://doi.org/10.1093/ajrccm/aamag664 (PMID 43161986)

- 6 個 RCT 的 **individual patient data（n=3,622）**；主要終點 28 天死亡
- 不同高 PEEP regime（RM 型態、titration 方式）間**無 HTE**
- 「PaO₂/FiO₂ <200 較受益」只有在 **PEEP ≤8 cmH₂O 測量**時成立
- 預先註冊的 HTE 模型**外部驗證失敗**；oxygenation response／inflammatory subphenotype 的 HTE **未被新資料證實**

> 不要用單一 PaO₂/FiO₂ 門檻決定高 PEEP；判讀氧合反應務必註明「在哪個 PEEP 測量」。

---

# 脫離誘發肺水腫 (WIPE)：被低估的脫離失敗原因

## Liu J, Monnet X, et al. Am J Respir Crit Care Med 2026 — https://doi.org/10.1093/ajrccm/aamag614 (PMID 43152628)

- WIPE 佔脫離失敗近 **1/3**，常被忽略
- 機轉：負胸內壓 + adrenergic stress → 左心室舒張末壓↑ → 肺水腫 → SBT 失敗
- 獨立危險因子：**COPD、既有心臟病**；另 diastolic dysfunction、液體過載
- 診斷：由 PA catheter 轉向 echocardiography、hemoconcentration、BNP、**lung ultrasound**
- 處置：達成負液體平衡、恢復 preload responsiveness；nitrates／降壓藥可能有用

> 反覆 SBT 失敗（尤其 COPD／心臟病）務必主動評估 WIPE；床邊 LUS + BNP 實用。

---

<!-- _class: divider -->

# 3. 代謝與內分泌重症

---

# DKAT：Thiamine 作為 DKA 輔助治療 — 主要終點 negative

## Lee JH, Donnino MW, et al. Crit Care 2026 — https://doi.org/10.1186/s13054-026-05952-8 (PMID 43167898)

- 單中心、雙盲、安慰劑對照 RCT；**n=100**（52 thiamine / 48 placebo）
- IV thiamine 200 mg q12h × 2 天
- **主要終點：24h bicarbonate 變化 → 兩組無差異（p=0.343）= negative**
- 次要：ICU LOS 較短（1.2 vs 1.5 天；adjusted GMR diff 0.7，95% CI 0.5–0.9，p=0.008）；insulin 時間無差異

> 主要生化終點陰性；ICU LOS 為未設檢力之次要終點。**不足以支持 DKA 常規給 thiamine**；僅對疑似 thiamine 缺乏者（酗酒、營養不良）補充仍合理。

---

<!-- _class: divider -->

# 4. 心跳停止、復甦與神經重症

---

# IHCA 急救時間與存活：GWTG-Resuscitation（n=308,517）

## Holmberg MJ, Andersen LW, et al. Resuscitation 2026 — https://doi.org/10.1016/j.resuscitation.2026.111410 (PMID 43139155)

- 美國 GWTG-Resuscitation，2009–2024，成人 index IHCA；存活至出院 23%
- 醫院層級急救持續時間每增 5 分鐘：aRR **1.02（95% CI 0.99–1.05，p=0.19）= 整體無顯著關聯**
- **依初始心律有顯著交互作用（p<0.001）**：
  - **Non-shockable rhythm**：急救時間較長 → 較高存活
  - Shockable rhythm：無此關聯

> 對不可電擊心律，不宜過早終止急救。

---

# IHCA 發生「地點」與存活呈階梯關係（日本 JIPAD）

## Takano H, Doi K, et al. Resuscitation 2026 — https://doi.org/10.1016/j.resuscitation.2026.111424 (PMID 43160291)

- JIPAD 2015–2024，心跳停止後緊急入 ICU 成人，**n=5,397**

| 發生地點 | 粗存活率 | aOR（vs 一般病房） |
|------|:---:|:---:|
| 一般病房 | 39.0% | 1（參考） |
| HDU | 45.3% | 1.18 (0.89–1.56) |
| 手術室 | **55.8%** | **1.60 (1.37–1.88)** |

> 反映監測密度、護病比與病人組成差異；支持強化一般病房監測與惡化前反應（早期辨識）。

---

# SSEP 預後判讀的麻醉混淆 + 無人機送 AED

## Tello-Valdés A, et al. Resuscitation — https://doi.org/10.1016/j.resuscitation.2026.111428 (PMID 43166820)｜Song C, et al. Resuscitation — https://doi.org/10.1016/j.resuscitation.2026.111426 (PMID 43160290)

- **SSEP 麻醉混淆**（11 名神經正常受試者）：propofol 下 **N20 全數可辨識**，**N70 於 10/11 人雙側消失** → 以中潛時波形（N70）做心跳停止後 neuroprognostication 時，鎮靜／麻醉是重要混淆因子；勿據 N70 消失逕判不良預後
- **無人機送 AED**（澳洲 NSW 建模）：在「早 ≥3 分鐘」人群平均省時 **5.6–12.8 分鐘**；山區／海岸效益最大 → OHCA 存活鏈的系統層級創新

---

<!-- _class: divider -->

# 5. 譫妄與血流動力學

---

# ICU 譫妄篩檢：S-PTD 遠勝 CAM-ICU

## Maldonado JR, et al. Crit Care Med 2026 — https://doi.org/10.1097/CCM.0000000000007413 (PMID 43153539)

- 前瞻三盲觀察；心臟外科 ICU，n=196（612 組評估），對照 DSM-5 精神科診斷

| 工具 | Sensitivity | Specificity | NPV | AUC |
|------|:---:|:---:|:---:|:---:|
| **CAM-ICU** | **23.6%** | 99.8% | 78.9% | — |
| **S-PTD** | **94.5%** | 83.6% | 97.9% | **0.934** |

- CAM-ICU 漏掉 76.6% hypoactive 譫妄；S-PTD 由護理端填寫、對無法配合者仍可完成

> CAM-ICU 陰性不能排除譫妄（尤其 hypoactive）。S-PTD 敏感度高、適合護理常規；惟單中心、特異度較低，陽性仍須臨床確認。

---

# 心因性休克：衰竭性心臟病 vs 急性心肌梗塞

## Jain H, Vallabhajosyula S, et al. Shock 2026;66(6) — https://doi.org/10.1097/SHK.0000000000002868 (PMID 43018538)

- 比較 decompensated **HF** 與 **AMI** 續發之 cardiogenic shock 的結果
- 兩種病因在病生理、支持策略與預後上並不相同
- 臨床分型（HF-CS vs AMI-CS）有助於個別化處置（詳細數據以原文為準）

---

<!-- _class: divider -->

# 6. 其他值得關注 (Honorable Mentions)

---

# GOLD-1 輕度 COPD + CPAP 嗜睡改善與心血管結果

## Aaron SD, et al. Lancet Respir Med — https://doi.org/10.1016/S2213-2600(26)00319-X (PMID 43154164)｜Trzepizur W, et al. Chest — https://doi.org/10.1016/j.chest.2026.12.011 (PMID 43180103)

- **GOLD-1（FEV₁ ≥80%）COPD**（GOLD 科學委員會報告）：人數最多卻多未診斷；全體戒菸＋疫苗，低症狀者 **LAMA 單方**起始，高症狀／惡化依現行 GOLD；許多人症狀與惡化和「輕」不成比例 → 建議每年追蹤 spirometry
- **CPAP 早期嗜睡改善與長期心血管**（Pays de la Loire，n=1,986，追蹤 10 年）：6 個月 ESS 改善 >2 分者 MACE aHR **0.77**（p=0.007），有劑量反應；為觀察性關聯、非因果，可作為辨識受益者的簡單標記

---

<!-- _class: ref -->

# 參考文獻（一）

1. Schmoch T, et al. Identification of Patients at Risk for Sepsis-Related Coagulopathy. *Crit Care Med* 2026. https://doi.org/10.1097/CCM.0000000000007436 (PMID 43153541)
2. McKenzie CA, et al; ESICM. Pharmacotherapy expertise in the ICU: ESICM position paper. *Intensive Care Med* 2026. https://doi.org/10.1007/s00134-026-08668-z (PMID 43158837)
3. Nguyen TN, et al. Composite Acidosis Score in Septic Shock. *Shock* 2026. https://doi.org/10.1097/SHK.0000000000002963 (PMID 43117898)
4. Thille AW, et al. SBT with PSV or T-piece before extubation in high-risk patients. *Chest* 2026. https://doi.org/10.1016/j.chest.2026.11.041 (PMID 43154276)
5. Smit JM, et al. HTE of High PEEP on Survival in ARDS. *Am J Respir Crit Care Med* 2026. https://doi.org/10.1093/ajrccm/aamag664 (PMID 43161986)
6. Liu J, Monnet X, et al. Weaning-induced pulmonary edema: a narrative review. *Am J Respir Crit Care Med* 2026. https://doi.org/10.1093/ajrccm/aamag614 (PMID 43152628)
7. Lee JH, Donnino MW, et al. Thiamine in DKA (DKAT) RCT. *Crit Care* 2026;30(1). https://doi.org/10.1186/s13054-026-05952-8 (PMID 43167898)

---

<!-- _class: ref -->

# 參考文獻（二）

8. Holmberg MJ, Andersen LW, et al. Duration of Resuscitation and Outcomes in IHCA. *Resuscitation* 2026. https://doi.org/10.1016/j.resuscitation.2026.111410 (PMID 43139155)
9. Takano H, Doi K, et al. Pre-ICU location and survival after IHCA (Japan). *Resuscitation* 2026. https://doi.org/10.1016/j.resuscitation.2026.111424 (PMID 43160291)
10. Tello-Valdés A, et al. N70 suppression with maintained N20 during propofol: implications for SSEP neuroprognostication. *Resuscitation* 2026. https://doi.org/10.1016/j.resuscitation.2026.111428 (PMID 43166820)
11. Song C, et al. Spatial effects of drone delivery of AEDs. *Resuscitation* 2026. https://doi.org/10.1016/j.resuscitation.2026.111426 (PMID 43160290)
12. Maldonado JR, et al. Diagnostic accuracy of Stanford Proxy Test for Delirium in CV-ICU. *Crit Care Med* 2026. https://doi.org/10.1097/CCM.0000000000007413 (PMID 43153539)
13. Jain H, Vallabhajosyula S, et al. Cardiogenic Shock: HF vs AMI. *Shock* 2026;66(6):1262-1265. https://doi.org/10.1097/SHK.0000000000002868 (PMID 43018538)
14. Aaron SD, et al. Mild airflow obstruction COPD (GOLD-1): GOLD Science Committee report. *Lancet Respir Med* 2026. https://doi.org/10.1016/S2213-2600(26)00319-X (PMID 43154164)
15. Trzepizur W, Gagnadoux F, et al. Early sleepiness improvement on CPAP and long-term CV outcomes. *Chest* 2026. https://doi.org/10.1016/j.chest.2026.12.011 (PMID 43180103)

---

<!-- _class: lead -->

# 謝謝聆聽

## Q & A

**謝慕揚 MD, PhD, FESC**

Critical Care 雙週期刊回顧 | 2026-12-15
