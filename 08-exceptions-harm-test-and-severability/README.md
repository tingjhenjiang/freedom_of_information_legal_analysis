# Q08. Exceptions, Harm Test, Severability & Conflicts with Privacy / Secrecy Laws / 不公開例外、損害測試、資訊分離原則與個資法衝突

## English

### 1. Issue Overview

When can public authorities legitimately refuse access to information? How do Taiwan's broad statutory exemptions—such as "internal drafts and preparatory work" (Art. 18(1)(3)) and "personal privacy" (Art. 18(1)(6)) interacting with the Personal Data Protection Act (PDPA)—clash with international standards requiring narrow exemptions, a **harm test**, a **public interest override**, and **severability / partial access** (Art. 18(2))?

### 2. Mapped RTI Rating Indicators

- **Indicator 28**: *"The standards in the RTI Law trump restrictions on information disclosure (secrecy provisions) in other legislation to the extent of any conflict."* (Max 4 points)
- **Indicator 29**: *"The exceptions to the right of access are consistent with international standards..."* (Max 10 points; deductions for broader/extra exemptions)
- **Indicator 30**: *"A harm test applies to all exceptions, so that it is only where disclosure poses a risk of actual harm to a protected interest that it may be refused."* (Max 4 points)
- **Indicator 31**: *"There is a mandatory public interest override..."*
- **Indicator 34**: *"There is a severability clause so that where only part of a record is covered by an exception the remainder must be disclosed."* (Max 2 points)

### 3. Research Findings, Claims & Arguments

#### A. Overbroad Exemptions & Conflict with the Personal Data Protection Act (PDPA)
In the underlying cases (`FN4`), the university refused disclosure of aggregated student-aid statistics by simultaneously invoking:
1. **Freedom of Government Information Law Art. 18(1)(3)** (*"internal drafts and preparatory work prior to decision-making"*), even for historical statistics unrelated to pending decisions; and
2. **Art. 18(1)(6)** (privacy) combined with **PDPA Art. 16** (restricting use beyond the original collection purpose).

Crucially, because **unique keys** (like student IDs) enable indirect re-identification (`linkability`, cf. J.Y. Interpretation No. 603 on biometric fingerprints), agencies block raw microdata on privacy grounds, refuse **pseudonymization/de-identification** by claiming "no duty to process," and then also refuse **aggregated statistics** as "not existing information"—creating a catch-22 that immunizes public data from scrutiny.

#### B. International Human Rights Standards for Limiting Access
- **IACtHR *Claude Reyes et al. v. Chile* (2006, paras. 88–93)**: Restrictions must be (1) **prescribed by law** (not administrative discretion), (2) pursue a **legitimate aim** expressly listed in ACHR Art. 13(2) (rights/reputation of others, national security, public order, public health/morals), (3) be **necessary in a democratic society** (*pressing public interest*), and (4) adopt the **least restrictive means** proportional to the harm.
- **ECtHR *Magyar Helsinki Bizottság v. Hungary* (2016)**: Held that personal data relating to **public duties and public operations** (names/appointment process of public defenders) cannot be equated with private life simply to block accountability; the state failed to prove actual harm to privacy.
- **Separation of Right vs. Exception Balance**: Conflicts with privacy belong strictly to the **second-stage balancing/exemption test**, never as a reason to deny that *right to pubinf* exists in the first place (`P0441`).

#### C. Severability / Partial Access (Art. 18(2)) Broken by Refusal to Process
Taiwan's Article 18(2) already codifies **severability** (`資訊分離原則`: provide the non-exempt part). Yet in practice:
- De-identification techniques (`FN9`: randomization, generalization, noise addition, permutation, differential privacy, aggregation, *k*-anonymity, *l*-diversity, *t*-closeness) and video pixelation are the classic least-restrictive means to reconcile privacy with openness.
- However, the court in the second case (`P0251`, lines 892–895) bizarrely held that **a dataset is "not severable"** (`不適用資訊可分、處分可分原則`)—even though tabular datasets are inherently structured in rows and columns that can easily be dropped, masked, or aggregated!

### 4. Policy & Legislative Recommendations
- Expressly affirm **supremacy of the FOI Law** over conflicting secrecy clauses in other statutes (including reconciling PDPA Art. 16 so lawful FOI disclosure and anonymized/statistical release are never blocked by "original purpose" restrictions).
- Subject **every exemption** to a strict **actual harm test** and a **mandatory public interest override** (including hard overrides for human rights violations and corruption).
- Enforce **Article 18(2) severability** vigorously for digital/tabular datasets—explicitly recognizing column/row removal, masking, aggregation, and modern de-identification as mandatory severability methods.

### 5. Source Index & Key References
- **Paragraphs**: `P0076–P0078`, `P0141`, `P0233`, `P0251`, `P0427`, `P0430`, `P0441`
- **Footnotes**: `FN4`, `FN9`
- **Key Authorities**: Freedom of Government Information Law Art. 18(1)(3), 18(1)(6), 18(2); PDPA Art. 16; Judicial Yuan Interpretation No. 603; *Claude Reyes et al. v. Chile* (2006); *Magyar Helsinki Bizottság v. Hungary* (2016).

---

## 繁體中文

### 1. 爭議點與問題意識

公部門得於何種情形合法拒絕公開資訊？我國實務上寬泛援引「作成決定前之內部擬稿」（政府資訊公開法第 18 條第 1 項第 3 款）與「隱私／個人資料保護法第 16 條」（第 18 條第 1 項第 6 款）等規定，如何與國際標準要求之有限例外、**損害測試（harm test）**、**公益覆蓋（public interest override）**及**分離原則／部分公開（第 18 條第 2 項）**產生衝突？

### 2. 對應之 RTI Rating 指標

- **Indicator 28**：資訊公開法標準於衝突時優先於其他法規之保密規定（滿分 4 分）。
- **Indicator 29**：例外事由符合國際標準（滿分 10 分，逾越或過寬則扣分）。
- **Indicator 30**：所有例外均適用損害測試（實際損害風險始得拒絕，滿分 4 分）。
- **Indicator 31**：設有強制性公益覆蓋條款（及人權侵害／貪腐等絕對覆蓋）。
- **Indicator 34**：設有分離原則條款，僅部分受例外涵蓋時其餘部分必須公開（滿分 2 分）。

### 3. 研究發現、主張與論證

#### A. 過寬之例外與個資法衝突造成之雙重困境
在本案中（`FN4`），x同時援引：
1. **政府資訊公開法第 18 條第 1 項第 3 款**（內部擬稿及準備作業）駁回歷年助學統計請求；
2. **第 18 條第 1 項第 6 款及個人資料保護法第 16 條**（隱私與原蒐集目的限制）。

由於學號等 **unique key** 具可連結性（linkability，類比釋字第 603 號指紋），機關以隱私為由拒絕原始微資料，又以「無處理義務」拒絕假名化／去識別化，最後連請求「敘述統計」都以「不存在」駁回，形成永遠無法取得資訊的死結。

#### B. 國際人權法對限制資訊近用權之嚴格要件
- **美洲人權法院 *Claude Reyes et al. v. Chile* (2006, paras. 88–93)**：限制必須（1）嚴格依法規定（非行政裁量）、（2）追求公約明文允許之正當目的、（3）民主社會所必要（優勢公共利益）、（4）採較小侵害手段且合於比例。
- **歐洲人權法院 *Magyar Helsinki Bizottság v. Hungary* (2016)**：涉及公部門運作與法定任務執行之個資，不得直接等同私人生活予以封鎖；國家仍須證明公開將造成實際隱私損害。
- **層次區分**：隱私衝突僅屬後階段法益衡平問題，不得作為否定 *right to pubinf* 權利本身存在之理由（`P0441`）。

#### C. 資訊分離原則（第 18 條第 2 項）遭實務架空
- 去識別化技術（`FN9`：隨機亂數化、概略化、加雜訊、置換、差分隱私、聚集、k-匿名化、l-多樣性、t-相似性）與影片馬賽克皆屬兼顧隱私與公開之較小侵害手段。
- 然而第二案判決（`P0251`）竟宣稱資料庫**資料組（dataset）「不適用資訊可分、處分可分原則」**，完全違背表格式資料可輕易刪除欄（column）、列（row）或取代值之基本常識。

### 4. 政策與修法建議
- 明定**政府資訊公開法優先於他法保密條款**，並釐清個資法第 16 條「原蒐集目的」不得阻礙法定資訊公開與去識別化／統計揭露。
- 為**所有例外條款**增訂明確之**實際損害測試**與**強制公益覆蓋條款**。
- 強化**第 18 條第 2 項分離原則**，明文確認刪除行列、遮蔽、統計聚集與現代去識別化技術均屬法定分離提供義務。

### 5. 來源索引與主要參考文獻
- **對應段落**：`P0076–P0078`、`P0141`、`P0233`、`P0251`、`P0427`、`P0430`、`P0441`
- **對應註腳**：`FN4`、`FN9`
- **主要引用**：詳見上方英文版 Section 5。

---

## Full References / 完整參考文獻

1. 政府資訊公開法（Freedom of Government Information Law），全國法規資料庫。https://law.moj.gov.tw/LawClass/LawAll.aspx?pcode=I0020026
2. 個人資料保護法（Personal Data Protection Act），全國法規資料庫。https://law.moj.gov.tw/LawClass/LawAll.aspx?pcode=I0050021
3. *Claude Reyes et al. v. Chile*, IACHR Series C No. 151 (Inter-American Court of Human Rights 2006). http://www.corteidh.or.cr/docs/casos/articulos/seriec_151_ing.pdf
4. *Magyar Helsinki Bizottság v. Hungary*, App. No. 18030/11 [GC] (European Court of Human Rights 2016). https://hudoc.echr.coe.int/eng?i=001-167828
