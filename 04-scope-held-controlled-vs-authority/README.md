# Q04. Scope of Authority & Control: "Held / Controlled" vs. "Created or Acquired" & "Within Authority" / 機關掌握範圍：「持有／控制」vs「作成或取得」及「職權範圍內」

## English

### 1. Issue Overview

Taiwan's Freedom of Government Information Law Article 3 restricts disclosure to information **"created or acquired within the scope of authority and existing [in records]"** (`職權範圍內作成或取得而存在`). How do these qualifiers—*created/acquired* and *within authority*—create massive blind spots compared with international standards centered on **"held or controlled"**?

### 2. Mapped RTI Rating Indicator

- **Indicator 5**: *"The right of access applies to all material held by or on behalf of public authorities which is recorded in any format, regardless of who produced it."*
- **Extension beyond Indicator**: Directly challenges the *"within authority"* (`職權範圍內`) restriction and *"source-origin"* limitations under Taiwan's Article 3, proposing **"held"** (`持有`)—a broader standard than even "controlled"—regardless of origin or legal mandate wording.

### 3. Research Findings, Claims & Arguments

#### A. Information Lifecycle Gaps Caused by "Created or Acquired and Existing"
Using **Luciano Floridi's (2010)** information life cycle (`create/generate` → `collect` → `record/store` → `process/use`), the research demonstrates that a strict reading of Taiwan's Article 3 captures only:
> `((Stage 1: create/generate) ∪ (Stage 2: collect)) ∩ (Stage 3: record/store)`

This systematically excludes three huge categories of government-controlled information:
- **Category A** (`(Stage 1 ∪ Stage 2) − Stage 3`): Information generated or collected but never materialized/recorded (e.g., unrecorded executive meetings).
- **Category B** (`Stage 3 − (Stage 1 ∪ Stage 2)`): Information merged or materialized only at the **storage layer** (e.g., cross-unit relational databases holding both admissions and financial-aid records, neither of which originated in one single unit).
- **Category C** (`Stage 4 − (Stage 1 ∪ Stage 2 ∪ Stage 3)`): Information produced via **processing** (e.g., statistical aggregations, joined datasets, extracted fields like admission year embedded inside student IDs, live spreadsheet formulas/outputs, de-identified or accessible versions).

In the research's *Figure 1* analysis (`資訊與權力控制關係分析示意圖`), if raw records `raw(M)` and `raw(N)` belong to units A and B respectively, while combined/processed info spans `M ∪ N` and `M ∩ N`, restricting access to raw, single-unit records yields only `(raw(M) ∪ raw(N)) − (raw(M) ∩ raw(N))` (`Q`), leaving a vast **unmonitored accountability gap (`P − Q`)** inside the total set of information actually controlled by the authority (`P`).

![Figure 1: Information and Power-Control Relationship](venn-diagram-information-control.svg)

#### B. Harms of the "Within Authority" (職權範圍內) Requirement
1. **Unfair burden & vagueness**: Forces requesters to search statutory mandates to prove a legal nexus between an agency's competence and the requested data—violating the principle of legal clarity.
2. **Routine-business loophole**: Enables agencies to claim cross-domain or ad-hoc data (e.g., teaching hospital human-research data without explicit statutory listing in Supreme Administrative Court 105 Pan 532) fall outside "routine authority."
3. **Origin/source exclusion**: Allows agencies to deny data obtained from third parties (e.g., household income data collected from tax centers for student-loan verification) or data transferred from another agency solely to evade requests.
4. **High-level gray zones**: Leaves major political governance records unclear—e.g., Presidential Office "Policy Coordination Meetings" (執政決策協調會議), legislators' coordination meetings with agencies, lobbying records, and court-commissioned public-opinion survey datasets.

#### C. Comparative Law: "Held" vs. "Controlled"
- **Canada ATIA 1985 §2(1)**: Covers records **"under the control of"** a government institution.
- **UK FOIA 2000 §1(4)**: Covers information **"held"** at the time a request is received.
- **Key distinction noted by the research**: **`"held"` (持有) is broader than `"controlled"` (控制)**. "Control" implies monopoly (where citizens cannot obtain the data elsewhere), whereas "held" requires disclosure even when information could theoretically be sought elsewhere—better fulfilling popular sovereignty.
- **India RTI Act 2005 §2(f)**: Even includes *"information relating to any private body which can be accessed by a public authority under any other law."*
- **Latvia Freedom of Information Law §2(1)**: Covers information *"at the disposal of institutions or which an institution in conformity with its competence has a duty to create."*
- *(Notable contrast, `FN58`)*: China's 2019/2007 Open Government Information Regulations Art. 2 similarly uses *"created or obtained in the course of performing duties"*, illustrating how narrow Taiwan's phrasing is in global comparison.

### 4. Policy & Legislative Recommendations
- Amend Article 3 to remove `"職權範圍內"` (*within authority*) and replace `"作成或取得而存在"` (*created or acquired and existing*) with **`"事實上持有或得持有、掌握或控制"` (*actually held, accessible to, or controlled by the authority*)**, regardless of origin, transfer, legal-source wording, or whether obtained from a third party.
- Expressly affirm that information stored in shared/merged databases or transferred between agencies remains covered.

### 5. Source Index & Key References
- **Paragraphs**: `P0073–P0081`, `P0083–P0108` (*Figure 1*), `P0115–P0133` (*Figure 2*), `P0148–P0155`, `P0195–P0198`, `P0205–P0206`
- **Footnotes**: `FN11–FN12`, `FN14–FN15`, `FN58`
- **Key Authorities**: Canada ATIA 1985 §2(1); UK FOIA 2000 §1(4); India RTI Act 2005 §2(f); Latvia FOI Law §2(1); OAS Model Inter-American Law Art. 34; Floridi (2010); Coppel & Angel (2014); Supreme Administrative Court 105 Pan No. 532.

---

## 繁體中文

### 1. 爭議點與問題意識

我國政府資訊公開法第 3 條將範圍限縮於「**職權範圍內作成或取得而存在**」之資訊。相較於國際標準採行之「**持有或控制（held or controlled）**」，「作成或取得」與「職權範圍內」等要件如何造成重大監督漏洞？

### 2. 對應之 RTI Rating 指標

- **Indicator 5**：適用於公部門或其代表所持有之一切資料，不論產製者為何。
- **延伸論點**：本研究進一步批判「職權範圍內」要件與「來源限制」，主張應採比「控制」更廣之**「持有（held）」**標準，不論資訊來源、動機、過程或法條文字對應與否。

### 3. 研究發現、主張與論證

#### A. 「作成或取得而存在」造成之資訊生命循環缺口
對照 **Luciano Floridi (2010)** 資訊生命循環（發生 → 集結／傳輸 → 記錄／儲存 → 處理／使用），嚴格解釋第 3 條僅涵蓋：
> `(階段一 作成 ∪ 階段二 取得) ∩ 階段三 記錄儲存`

導致三大類機關實際掌握之資訊遭排除：
- **A 類**：已發生或集結，但未記錄儲存（例如刻意不製作會議紀錄之高層會議）。
- **B 類**：未於單一業務源頭端發生，而係於**資料庫儲存端整合形成**（例如同時含招生與助學屬性之校務資料庫）。
- **C 類**：經**處理（process）後具體化**之資訊（統計資料、串連資料集、自學號抽取之入學年度、試算表即時運算結果、去識別化或無障礙格式資料）。

依本文**圖 1**（資訊與權力控制關係分析示意圖）之集合推演，若將範圍限於單一業務之原始紀錄 `raw(M)`、`raw(N)` 且禁止交集／串連，人民僅能得知 `(raw(M) ∪ raw(N)) − (raw(M) ∩ raw(N))`（`Q`），使機關實質控制範圍（`P`）產生龐大之監督真空區間（`P − Q`）。

![圖 1：資訊與權力控制關係分析示意圖](venn-diagram-information-control.svg)

#### B. 「職權範圍內」要件之四大弊端
1. **違反明確性原則並增加舉證負擔**：迫使人民費力檢索法規來源以證明機關職權與資訊間之法律對應關係。
2. **例行公務漏洞**：容許機關主張非屬「例行公務過程」之資料（如最高行 105 判 532 涉及醫療法未明文之教學醫院人體研究資料）免予公開。
3. **不當來源限制**：機關得以「資料來自第三方」（如向財稅中心調取之家戶所得）或「他機關移轉而來」為由抗辯非屬自身職權範圍。
4. **高層治理灰色地帶**：如總統府「執政決策協調會議」、立法委員協調會、利益團體遊說紀錄及司法院委託民調資料集，皆可能因法無明文而被排除。

#### C. 比較法：「持有」優於「控制」
- **加拿大 ATIA 1985 §2(1)**：採政府機構「**控制（under the control of）**」。
- **英國 FOIA 2000 §1(4)**：採收到申請時「**持有（held）**」。
- **關鍵區分**：「持有」之範圍大於「控制」。「控制」接近壟斷意涵，「持有」則不以人民無法自行取得為前提，更能落實國民主權。
- **印度 RTI Act 2005 §2(f)**：並涵蓋公部門依法得向私法人取得之資訊。
- **拉脫維亞 FOI Law §2(1)**：涵蓋機關可支配或其職權應產製之資訊。
- *（對照 `FN58`）*：中華人民共和國政府信息公開條例第 2 條同樣採用「履行職責過程中製作或者獲取」，凸顯臺灣條文用語之落後。

### 4. 政策與修法建議
- 刪除第 3 條「職權範圍內」文字，將「作成或取得而存在」修正為**「事實上持有、掌握或控制，或依法得取得、接近使用之資訊」**，不拘來源與跨單位／跨機關移轉情形。

### 5. 來源索引與主要參考文獻
- **對應段落**：`P0073–P0081`、`P0083–P0108`（圖 1）、`P0115–P0133`（圖 2）、`P0148–P0155`、`P0195–P0198`、`P0205–P0206`
- **對應註腳**：`FN11–FN12`、`FN14–FN15`、`FN58`
- **主要引用**：詳見上方英文版 Section 5。

---

## Full References / 完整參考文獻

1. 政府資訊公開法（Freedom of Government Information Law），全國法規資料庫。https://law.moj.gov.tw/LawClass/LawAll.aspx?pcode=I0020026
2. Access to Information Act, R.S.C., 1985, c. A-1 (Canada). https://laws-lois.justice.gc.ca/eng/acts/a-1/
3. *Freedom of Information Act 2000*, c. 36 (United Kingdom). https://www.legislation.gov.uk/ukpga/2000/36/contents
4. *Right to Information Act, 2005*, No. 22 of 2005 (India). https://rti.gov.in/rtiact.asp
5. *Freedom of Information Law* (Informācijas atklātības likums) (Latvia, 2015 version). https://likumi.lv/ta/en/en/id/50601-freedom-of-information-law
6. Organization of American States. (2010). *Model Inter-American Law on Access to Public Information*. http://www.rti-rating.org/wp-content/uploads/OAS-model-Law.pdf
7. Floridi, L. (2010). *Information: A Very Short Introduction*. Oxford University Press. http://site.ebrary.com/id/10485527
8. Coppel, P., & Angel, J. (2014). *Information Rights: Law and Practice* (4th ed.). Hart Publishing.
