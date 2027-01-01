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
  section.ref { font-size: 0.58em; }
  section.ref h1 { font-size: 1.4em; }
  section.abbr { font-size: 0.55em; }
  section.abbr h1 { font-size: 1.3em; }
  section.abbr table { font-size: 1em; }
footer: '謝慕揚 MD, PhD, FESC | Critical Care Biweekly Review | 2027-01-01'
---

<!-- _class: lead -->

# Critical Care 雙週期刊回顧

## 2026-12-18 ～ 2027-01-01

**謝慕揚 MD, PhD, FESC** | 2027-01-01

涵蓋：ICM、Critical Care、AJRCCM、Chest、Resuscitation、Lancet Respir Med、Ann Intensive Care、Shock（CCM 本期無新刊）

---

<!-- _class: abbr -->

# 常用縮寫對照（一）

| 縮寫 | 全名 |
|------|------|
| RCT / TTE | Randomized Controlled Trial / Target Trial Emulation 目標試驗模擬 |
| OR / HR / aHR / sHR | Odds Ratio / (Adjusted / Subdistribution) Hazard Ratio |
| RR | Relative Risk（相對風險）／ Rate Ratio（發生率比）／ Respiratory Rate（呼吸頻率） |
| CI / AUC / AUROC | Confidence Interval / Area Under (ROC) Curve |
| VKA / DOAC | Vitamin K Antagonist / Direct Oral Anticoagulant |
| PCC / FFP | Prothrombin Complex Concentrate / Fresh Frozen Plasma |
| PE / IHR / CDT | Pulmonary Embolism / Intermediate-High-Risk / Catheter-Directed Thrombolysis |
| BNP / cTnI | Brain Natriuretic Peptide / Cardiac Troponin I |
| CAP / VAP / CDI | Community-Acquired / Ventilator-Associated Pneumonia / C. difficile Infection |
| MDRO / PCT | Multidrug-Resistant Organisms / Procalcitonin |
| ICD-10-CM | International Classification of Diseases, 10th Revision, Clinical Modification |
| SOFA / GIDS | Sequential Organ Failure Assessment / Gastrointestinal Dysfunction Score |

---

<!-- _class: abbr -->

# 常用縮寫對照（二）

| 縮寫 | 全名 |
|------|------|
| MAP / NED / CO | Mean Arterial Pressure / Norepinephrine-Equivalent Dose / Cardiac Output |
| PLR | Passive Leg Raising 被動抬腿試驗 |
| VA- / VV-ECMO | Veno-Arterial / Veno-Venous Extracorporeal Membrane Oxygenation |
| LV / RV / IABP | Left / Right Ventricular / Intra-Aortic Balloon Pump |
| ARDS / PEEP / PEEPi | Acute Respiratory Distress Syndrome / (Intrinsic) Positive End-Expiratory Pressure |
| MP / TBI / CPP | Mechanical Power / Traumatic Brain Injury / Cerebral Perfusion Pressure |
| AKI / RRT / SID | Acute Kidney Injury / Renal Replacement Therapy / Strong Ion Difference |
| CPR / ECPR / ROSC | (Extracorporeal) Cardiopulmonary Resuscitation / Return of Spontaneous Circulation |
| IHCA / OHCA / TOR | In-/Out-of-Hospital Cardiac Arrest / Termination of Resuscitation |
| ETCO₂ / NPV | End-Tidal Carbon Dioxide / Negative Predictive Value |
| ABI / HIBI / ICH | Acute Brain Injury（非踝肱比） / Hypoxic-Ischemic Brain Injury / Intracranial Hemorrhage |
| CPC / MRI / COPD / BEC | Cerebral Performance Category / MRI / COPD / Blood Eosinophil Count |

---

# 本期 10 大重點 (Key Pearls)（一）

> 1. **CHEST 2026 抗凝逆轉指引**：7 項建議**全數為條件性建議**；VKA 出血 PCC > FFP，DOAC 出血有望止血才逆轉，止血後建議重啟抗凝
> 2. **中風險 PE 導管溶栓 (CDT)**：降失代償（OR 0.30），但**未證實降死亡**且 IHR 擴大分析重大出血增（OR 1.91）→ 不支持常規施行
> 3. **非低血壓 PE 生物標記**：BNP 與 cTnI **不可互換**（kappa 0.232）；雙陽性 30 天事件率 17.6% vs 雙陰性 4.1%
> 4. **高齡 CAP 併敗血症**：Ceftriaxone 加 **clindamycin** 死亡率較高（22.5% vs 18.7%，OR 1.26）→ 無明確適應症勿常規併用
> 5. **Cefepime 神經毒性 TTE**：與 pip-tazo（RR 0.99）及 meropenem（RR 1.09）無差異（惟仰賴 ICD-10-CM 編碼）

---

# 本期 10 大重點 (Key Pearls)（二）

> 6. **ATHOS-3 事後分析**：併用 vasopressin 時 angiotensin-II 28 天死亡率較低（aHR 0.60，交互作用 p=0.029）→ 假說生成
> 7. **VV-ECMO 呼吸器調整**：適度降 driving pressure（−5.4 cmH₂O）與較低死亡相關，**調降 PEEP 可能有害（p=0.018）**
> 8. **PLR 電動床 vs 手動抬腿**：整體 AUC 差異不顯著（p=0.061），但**電動床特異度顯著較高（71.9% vs 53.1%，p=0.002）**
> 9. **CPR 連續 ETCO₂**：初始值無關 ROSC；第 20 分鐘 **ETCO₂ <10 mmHg 者 0/66 達成 ROSC**，但仍待外部驗證
> 10. **AfterROSC OHCA 營養**：早期營養與較低 90 天死亡相關（HR 0.6），但**腸缺血（p=0.04）與 VAP（p<0.001）增加**

---

<!-- _class: divider -->

# 1. 抗凝逆轉與急性肺栓塞

---

# CHEST 2026 指引：口服抗凝血劑嚴重出血與緊急手術

## [Douketis JD, Moores LK, et al. Chest 2026](https://doi.org/10.1016/j.chest.2026.11.048) | [PMID 43228259](https://pubmed.ncbi.nlm.nih.gov/43228259/)

- 評估 8 項 PICO 問題，產出 **7 項建議 — 全數為條件性建議（無強建議）**

| 臨床情境 | CHEST 2026 條件性建議 |
|---------|---------------------|
| **VKA (Vitamin K Antagonist) 嚴重出血** | 建議以 **PCC (Prothrombin Complex Concentrate)** 逆轉，優於 FFP |
| **VKA 緊急／急診手術** | 建議以 FFP 或 PCC 逆轉，優於不逆轉 |
| **DOAC (Direct Oral Anticoagulant) 嚴重出血** | 有機會限制或停止出血時，建議逆轉優於不逆轉 |
| **嚴重出血後重啟抗凝** | VKA 與 DOAC 皆建議出血控制後**恢復抗凝** |

> 確定性實證仍有限，須依出血部位、服藥時間、腎功能與血栓風險個別化決策。

---

# 中風險 PE 導管導向溶栓 (CDT)：證據分層統合分析

## [Moreno-Mirón A, Cajigas HR, et al. Chest 2026](https://doi.org/10.1016/j.chest.2026.12.016) | [PMID 43228260](https://pubmed.ncbi.nlm.nih.gov/43228260/)

- 28 研究（**n=14,321**）：7 RCT（n=1,476，含 HI-PEITHO、PRAGUE-26）+ 21 觀察研究（n=12,845）

| 終點 | 證據來源 | OR (95% CI) | 判讀 |
|------|---------|-------------|------|
| **心肺失代償** | RCT（中等確定性） | **0.30 (0.16–0.57)** | 排除 HI-PEITHO 後 0.33 (0.05–2.05) |
| **90 天死亡率** | RCT（極低確定性） | 0.59 (0.06–5.34) | **無確定存活益處** |
| **7 天重大出血** | RCT / IHR 擴大分析 | 1.08 (0.44–2.65) / **1.91 (1.14–3.21)** | 擴大分析出血顯著上升 |
| **7 天輕微出血** | RCT / IHR 擴大分析 | 2.53 (0.90–7.12) / **4.56 (2.51–8.28)** | Bayesian 增加機率 93.8% |

> **不支持對所有中風險 PE 常規行 CDT**；應限縮於 PERT 精選之高風險 IHR 病人。

---

# 非低血壓 PE：BNP 與 Troponin I 不可互換（PROTECT）

## [Molina B, Jiménez D, et al. Chest 2026](https://doi.org/10.1016/j.chest.2026.12.025) | [PMID 43254298](https://pubmed.ncbi.nlm.nih.gov/43254298/)

- 前瞻多中心 PROTECT 世代次分析，**n=848** 非低血壓急性 PE
- Cardiac Troponin I (cTnI >0.05 ng/mL) 與 Brain Natriuretic Peptide (BNP >100 pg/mL) 一致性僅 **kappa 0.232**
- 獨立預測 30 天併發症：cTnI **OR 1.98 (1.08–3.56)**；BNP **OR 2.70 (1.47–4.94)**（交互作用 p=0.69）
- **雙陽性事件率 17.6%** vs 雙陰性 **4.1%**；單一判別力 BNP 優於 cTnI（AUROC **0.684 vs 0.595**，p=0.021）

> 兩指標分別反映心肌損傷與心室壁牽張，非低血壓 PE 應**同時檢測**以提升風險辨識。

---

<!-- _class: divider -->

# 2. 敗血症、抗生素與重症類固醇

---

# 高齡 CAP 併敗血症：Ceftriaxone 加 Clindamycin 反而增死

## [Oami T, Nakada TA, et al. Chest 2026](https://doi.org/10.1016/j.chest.2026.12.021) | [PMID 43240825](https://pubmed.ncbi.nlm.nih.gov/43240825/)

- 日本全國世代（2010–2020），≥65 歲 Community-Acquired Pneumonia (CAP) 併敗血症，**n=156,945**
- Propensity score overlap weighting（8 項敏感度分析一致，OR 1.25–1.63）：

| 指標 | Ceftriaxone + Clindamycin | Ceftriaxone 單用 | 估計值 (95% CI) |
|------|--------------------------|-----------------|----------------|
| **加權住院死亡率** | **22.5%** | 18.7% | **OR 1.26 (1.18–1.35)** / sHR 1.24 |
| 非吸入性肺炎亞群 | — | — | **OR 1.60 (1.44–1.77)** |
| 吸入性肺炎亞群 | — | — | OR 1.08 (0.98–1.18)（交互作用 p<0.001） |

> 併用組無抗生素天數較少、住院較長、費用較高（CDI 無差）。**無特定適應症不應常規加 clindamycin**。

---

# Cefepime 神經毒性風險：兩項大型目標試驗模擬

## [Park S, Micek ST, et al. Crit Care 2026;30](https://doi.org/10.1186/s13054-026-06438-3) | [PMID 43229271](https://pubmed.ncbi.nlm.nih.gov/43229271/)

- 美國 14 家醫院電子病歷（2023–2024），Target Trial Emulation (TTE) 評估住院新發譫妄／神經毒性（ICD-10-CM 碼）
- **Cefepime vs Piperacillin-Tazobactam（4,447 對）**：Relative Risk (RR) **0.99 (95% CI 0.80–1.22)**
- **Cefepime vs Meropenem（1,262 對）**：RR **1.09 (95% CI 0.75–1.59)**
- 30 天死亡率與住院天數均無差異，敏感度分析一致

> 單就神經毒性考量不應一概避用經驗性 cefepime；**但本研究仰賴 ICD-10-CM 編碼**，腎不全與意識改變者仍須調劑量並密切監測。

---

# 重症類固醇 OCEAN 高峰會 + 抗生素療程綜述

## [OCEAN Report. AJRCCM 2026](https://doi.org/10.1093/ajrccm/aamag680) ([PMID 43209816](https://pubmed.ncbi.nlm.nih.gov/43209816/)) | [Timsit JF, et al. AJRCCM 2027](https://doi.org/10.1093/ajrccm/aamag458) ([PMID 42809217](https://pubmed.ncbi.nlm.nih.gov/42809217/))

- **OCEAN 國際高峰會**（>40 位專家）：休克、重症 CAP、ARDS 類固醇仍缺頭對頭比較（藥別、fludrocortisone、療程）；主張 platform trials、病人中心終點與生物標記內型分層
- **重症抗生素療程綜述**（Timsit et al.）：
  - **支持短療程 (<7 天)**：來源控制良好之無併發症菌血症、腹腔內感染、Ventilator-Associated Pneumonia (VAP)（可輔以 Procalcitonin [PCT]）
  - **勿貿然縮短**：*S. aureus* 菌血症、非發酵革蘭氏陰性桿菌、MDRO、侵襲性念珠菌症、免疫不全及留置人工物

---

<!-- _class: divider -->

# 3. 血流動力學、升壓劑與 ECMO

---

# ATHOS-3 事後分析：Vasopressin + Angiotensin-II 交互作用

## [Leisman DE, et al. Ann Intensive Care 2027;17(1):100214](https://doi.org/10.1016/j.aicoj.2026.100214) | [PMID 43208630](https://pubmed.ncbi.nlm.nih.gov/43208630/)

- 兒茶酚胺難治型血管擴張性休克（n=321，67% 基線使用 vasopressin），IPTW 雙重穩健分析

| 終點 | 基線併用 Vasopressin | 基線未用 Vasopressin | P interaction |
|------|:---:|:---:|:---:|
| **28 天死亡率（Ang-II vs 安慰劑）** | **48.6% vs 63.5%** | 40.4% vs 35.2% | — |
| **死亡率 aHR (95% CI)** | **0.60 (0.40–0.90), p=0.0133** | 1.40 (0.75–2.62) | **0.0290** |
| **第 7 天脫離 RRT（基線 RRT 者）** | **38.2% vs 7.7% (p=0.0008)** | 42.9% vs 36.4% (p=0.74) | 0.059 |

> 第 3 小時 MAP 增量（+7 mmHg）兩組相同。**屬非隨機分組之 post-hoc，視為假說生成**，需前瞻試驗驗證。

---

# VA-ECMO 血流動力學 + VV-ECMO 啟動呼吸器調整

## [Amiot M, et al. Ann Intensive Care 2027](https://doi.org/10.1016/j.aicoj.2026.100212) ([PMID 43214515](https://pubmed.ncbi.nlm.nih.gov/43214515/)) | [Felber J, et al. AJRCCM 2026](https://doi.org/10.1093/ajrccm/aamag681) ([PMID 43212754](https://pubmed.ncbi.nlm.nih.gov/43212754/))

- **VA-ECMO 病生理綜述**：靜脈引流降 RV 前負荷、動脈回輸升 LV 後負荷 → 留意**主動脈根部血栓、肺水腫（LV unloading）、雙重循環差異性低血氧**（測右側橈動脈）與微循環脫鉤
- **VV-ECMO 啟動 ±6h 呼吸器調整（ARDS，n=484）**：
  - **Driving pressure 呈 U 型**：適度調降（最低點 **−5.4 cmH₂O**，p=0.006）與較低死亡率相關
  - **調降 PEEP 與較高死亡率相關（p=0.018）**；呼吸頻率（p=0.71）與 Mechanical Power（p=0.14）無顯著關聯

> VV-ECMO 啟動時應適度降 driving pressure、**避免輕易降 PEEP**（觀察性假說生成）。

---

# 休克病人被動抬腿試驗 (PLR)：手動抬腿 vs 電動病床

## [Cai XE, Xu JY, et al. Crit Care 2026;30](https://doi.org/10.1186/s13054-026-06365-3) | [PMID 43224457](https://pubmed.ncbi.nlm.nih.gov/43224457/)

- 前瞻單中心，32 位休克病人、**66 次配對量測**；輸液反應陽性定義為輸液挑戰 ΔCO >10%（51.5%）

| 指標 | 電動病床 PLR | 手動抬腿 PLR | p 值 |
|------|:---:|:---:|:---:|
| **AUC** | 0.840 | 0.745 | **0.061（NS）** |
| **特異度 (Specificity)** | **71.9%** | 53.1% | **0.002** |
| 探索性 Youden 切點 (ΔCO) | 10.53% | 12.74% | — |

> 整體 AUC 差異未達顯著，但**手動抬腿特異度明顯較低（偽陽性多）**；條件許可應採標準電動病床轉位。

---

<!-- _class: divider -->

# 4. 機械通氣、呼吸肌與生理目標

---

# 重症 U/J 型生理曲線 + 膈肌外呼吸肌評估

## [Massimo G, et al. Chest 2026](https://doi.org/10.1016/j.chest.2026.12.024) ([PMID 43250764](https://pubmed.ncbi.nlm.nih.gov/43250764/)) | [Rodrigues A, Brochard L, et al. AJRCCM 2026](https://doi.org/10.1093/ajrccm/aamag684) ([PMID 43221828](https://pubmed.ncbi.nlm.nih.gov/43221828/))

- **U 型／J 型生理目標綜述**：TBI (CPP/CO₂)、休克 (MAP)、AKI (pH/SID)、PaO₂、凝血皆呈 U/J 型；Driving pressure 與敗血症體溫（低體溫高死）呈 J 型 → **放棄單一線性目標，須依病人動態調整**
- **膈肌外吸氣與呼氣肌（Brochard 團隊）**：
  - 輔助吸氣肌活化與呼吸困難、脫離／拔管失敗相關
  - 腹壁呼氣肌活化干擾 PEEPi、高原壓與 driving pressure 量測，造成人機不同步
  - **Opioids 可誘發過度呼氣肌活化並導致肺泡去張開**

---

<!-- _class: divider -->

# 5. 心跳停止、復甦與心跳停止後照護

---

# CPR 期間連續 ETCO₂：與 ROSC 及終止急救預後

## [Yılmaz G, Aktaş İ, et al. Resuscitation 2026;230:111444](https://doi.org/10.1016/j.resuscitation.2026.111444) | [PMID 43223444](https://pubmed.ncbi.nlm.nih.gov/43223444/)

- 多中心前瞻觀察，**n=516**（246 IHCA + 270 OHCA；ROSC 29.3%），插管後每分鐘記錄 ETCO₂
- **初始 ETCO₂ 校正後與 ROSC 無顯著關聯**；第 3–30 分鐘連續差異顯著

| 時間點 | 未校正 AUC | 陰性預測值 (NPV) | 備註 |
|------|:---:|:---:|------|
| 第 10 分鐘 | 0.748 | 86.5% | 納入 ΔETCO₂ 後交叉驗證 AUC 0.767 |
| **第 20 分鐘** | **0.803** | **95.3%** | **ETCO₂ <10 mmHg 者 0/66 達 ROSC (95% CI 0–5.4%)** |
| 第 30 分鐘 | 0.899 | 99.6% | 僅 10 件 ROSC；排除末分鐘降至 0.793 |

> 心跳停止至監測起始時間未知，**不宜單憑單一門檻直接終止急救**，需外部驗證與整合臨床判斷。

---

# OHCA 後營養實務（AfterROSC）+ ECPR 床邊 0.23-T MRI

## [Renaudier M, et al. Ann Intensive Care 2027](https://doi.org/10.1016/j.aicoj.2026.100226) ([PMID 43260629](https://pubmed.ncbi.nlm.nih.gov/43260629/)) | [Shao R, et al. Crit Care 2026](https://doi.org/10.1186/s13054-026-06367-1) ([PMID 43218512](https://pubmed.ncbi.nlm.nih.gov/43218512/))

- **AfterROSC 營養（法國 21 ICU，n=1,313 機械通氣 >48h）**：
  - 73% 前 7 天接受營養（68% ≤48h、92% 腸道）；propensity 調整 90 天死亡 **HR 0.6 (0.5–0.7, p<0.001)**，無熱量劑量反應（p=0.5）
  - **但腸道缺血（p=0.04）與 VAP（p<0.001）較高**；觀察性研究易受適應症混淆，須留意灌流狀態
- **ECPR 床邊可攜式 0.23-T MRI（前瞻 n=36）**：
  - ROSC 後 72h 內 **100% 完成**（中位 1.8 天）、**0 SAE**（1 例暫時管路壓迫流量降）
  - 偵測 **Acute Brain Injury (ABI) 77.8%**：HIBI 55.6%、缺血性中風 19.4%、顱內出血 (ICH) 2.8%

---

<!-- _class: divider -->

# 6. 其他值得關注 (Honorable Mentions)

---

# Honorable Mentions

| 主題 / 期刊 | 重點與查證判讀 | 連結 |
|------------|---------------|------|
| **ARDS 細胞治療** (*ICM*) | MSCs 臨床試驗未見一致益處；轉向胞外囊泡、奈米載體與精準分層 | [PMID 43226844](https://pubmed.ncbi.nlm.nih.gov/43226844/) |
| **GUTPHOS：GIDS 驗證** (*Crit Care*) | 28 ICU (n=2,679)；獨立預測 28/90 天死亡，但加於 SOFA 上 C-stat 僅微增 (0.826→0.835) | [PMID 43218510](https://pubmed.ncbi.nlm.nih.gov/43218510/) |
| **Methylene Blue 於 CS/CA** (*Shock*) | 僅 6 動物 + 1 無對照人體研究；近期心肌梗塞模型無益 → **缺人體證據** | [PMID 40961396](https://pubmed.ncbi.nlm.nih.gov/40961396/) |
| **Mepolizumab 嗜酸性球 COPD** (*LRM*) | 3 項 Phase 3 合併 (n=2,089)：中重度惡化 RR 0.72–0.81；但 SGRQ 僅 BEC ≥300 降 2.2 分、BEC ≥500 住院未達顯著 | [PMID 43227953](https://pubmed.ncbi.nlm.nih.gov/43227953/) |

---

# Take Home Messages

> 1. **抗凝與 PE**：CHEST 抗凝逆轉 7 建議全屬條件性；中風險 PE 不常規 CDT；非低血壓 PE 同時測 BNP + cTnI
> 2. **感染與抗生素**：高齡 CAP 併敗血症勿常規加 clindamycin；cefepime 單就神經毒性非首選禁忌（但腎不全須調量）
> 3. **休克與 ECMO**：ATHOS-3 併用 vasopressin 屬假說生成；VV-ECMO 適度降 driving pressure、避免隨意降 PEEP；PLR 優先用電動病床
> 4. **復甦與神經重症**：CPR 看連續 ETCO₂ 趨勢勿只看初值；OHCA 早期餵食須防腸缺血與 VAP；ECPR 床邊 0.23-T MRI 可行

---

<!-- _class: ref -->

# 參考文獻（一）

1. [Douketis JD, et al. CHEST Guideline: OAC Bleeding & Urgent Surgery. *Chest* 2026](https://doi.org/10.1016/j.chest.2026.11.048) (PMID 43228259)
2. [Moreno-Mirón A, et al. CDT for Intermediate-Risk PE Meta-analysis. *Chest* 2026](https://doi.org/10.1016/j.chest.2026.12.016) (PMID 43228260)
3. [Molina B, et al. BNP and Troponin in Non-Hypotensive PE (PROTECT). *Chest* 2026](https://doi.org/10.1016/j.chest.2026.12.025) (PMID 43254298)
4. [Oami T, et al. Adjunctive Clindamycin With Ceftriaxone in Older CAP & Sepsis. *Chest* 2026](https://doi.org/10.1016/j.chest.2026.12.021) (PMID 43240825)
5. [Park S, et al. Cefepime vs Pip-Tazo/Meropenem Delirium TTE. *Crit Care* 2026;30](https://doi.org/10.1186/s13054-026-06438-3) (PMID 43229271)
6. [Ho JC, et al; OCEAN. Corticosteroids in Critical Illness Summit. *AJRCCM* 2026](https://doi.org/10.1093/ajrccm/aamag680) (PMID 43209816)
7. [Timsit JF, et al. Duration of Antibiotic Therapy in Sepsis. *AJRCCM* 2027;213(1):44-63](https://doi.org/10.1093/ajrccm/aamag458) (PMID 42809217)
8. [Leisman DE, et al. Vasopressin + Angiotensin-II (ATHOS-3). *Ann Intensive Care* 2027;17(1):100214](https://doi.org/10.1016/j.aicoj.2026.100214) (PMID 43208630)
9. [Amiot M, et al. Hemodynamics During VA-ECMO. *Ann Intensive Care* 2027;17(1):100212](https://doi.org/10.1016/j.aicoj.2026.100212) (PMID 43214515)
10. [Felber J, et al. Ventilator Adjustments During VV-ECMO in ARDS. *AJRCCM* 2026](https://doi.org/10.1093/ajrccm/aamag681) (PMID 43212754)

---

<!-- _class: ref -->

# 參考文獻（二）

11. [Cai XE, et al. Manual vs Mechanical-Bed PLR in Shock. *Crit Care* 2026;30](https://doi.org/10.1186/s13054-026-06365-3) (PMID 43224457)
12. [Massimo G, et al. U- and J-Shaped Relationships in Critical Illness. *Chest* 2026](https://doi.org/10.1016/j.chest.2026.12.024) (PMID 43250764)
13. [Rodrigues A, et al. Extra-Diaphragmatic Muscles in Respiratory Failure. *AJRCCM* 2026](https://doi.org/10.1093/ajrccm/aamag684) (PMID 43221828)
14. [Yılmaz G, et al. Serial ETCO2 During CPR. *Resuscitation* 2026;230:111444](https://doi.org/10.1016/j.resuscitation.2026.111444) (PMID 43223444)
15. [Renaudier M, et al. Nutritional Practices After OHCA (AfterROSC). *Ann Intensive Care* 2027;17(1):100226](https://doi.org/10.1016/j.aicoj.2026.100226) (PMID 43260629)
16. [Shao R, et al. Portable 0.23-T MRI After ECPR. *Crit Care* 2026;30](https://doi.org/10.1186/s13054-026-06367-1) (PMID 43218512)
17. [Salve P, et al. Cellular Therapies for ARDS. *Intensive Care Med* 2026](https://doi.org/10.1007/s00134-026-08657-2) (PMID 43226844)
18. [Reintam Blaser A, et al; GUTPHOS. Validation of GIDS. *Crit Care* 2026;30](https://doi.org/10.1186/s13054-026-06337-7) (PMID 43218510)
19. [Batchelor RJ, et al. Methylene Blue in CS and Cardiac Arrest. *Shock* 2027;67(1):31-38](https://doi.org/10.1097/SHK.0000000000002700) (PMID 40961396)
20. [Vogelmeier CF, et al. Mepolizumab in Eosinophilic COPD (Pooled Phase 3). *Lancet Respir Med* 2026](https://doi.org/10.1016/S2213-2600(26)00348-6) (PMID 43227953)

---

<!-- _class: lead -->

# 謝謝聆聽

## Q & A

**謝慕揚 MD, PhD, FESC**

Critical Care 雙週期刊回顧 | 2027-01-01 | 下次回顧：2027-01-15
