# Q11. Duty to Process, Understandability, Decoding, Decryption & De-identification / 處理義務、可理解性、解碼解密與去識別化

## English

### 1. Issue Overview

If a public authority stores information across normalized database tables, encodes social facts as numeric codes (`01`, `02`), embeds admission years inside student IDs, stores raw binary `0/1` signals, or encrypts files, can it escape disclosure by claiming it has **"no duty to process"** (`沒有處理義務`)? This is one of the **most original and technically detailed arguments** in the author's research.

### 2. Relationship to RTI Rating Indicators

- **No direct standalone indicator** in `indicators.xlsx`.
- *Partial intersections*: **Indicator 5** (format neutrality), **Indicator 17** (accessibility for special needs), and **Indicator 34** (severability/partial access). However, `indicators.xlsx` does **not** explicitly score a **duty to query/join databases, decode codebooks, decrypt self-encrypted data, compute spreadsheet outputs, or relocate "understandability" from the existence stage to the provision stage**.

### 3. Research Findings, Claims & Arguments

#### A. Why "No Duty to Process" Destroys FOI in Modern Databases
- **Database Normalization (`FN8`)**: To avoid redundant storage and update anomalies, modern relational databases split attributes across separate tables connected only via a **unique key / foreign key** (e.g., student ID). Requesters cannot ask for raw unique keys due to privacy (`linkability`), cannot join tables themselves without unique keys, and are refused joined/pseudonymized/statistical datasets because agencies claim *"no duty to process."*
- **Embedded / Unstructured Data**: E.g., x argued "admission year" does not exist separately because it is embedded inside the student ID—yet refused to provide student IDs for privacy reasons and refused to extract admission year as "processing."
- **Coding Without a Codebook**: Providing raw coded columns (e.g., `1`/`2` for gender, `01`/`02` for department, legislative progress codes) without a **codebook / coding sheet** leaves citizens with meaningless symbols.
- **Formulas Without Computed Values**: Under a narrow reading, if Spreadsheet A defines `A[i,j] = B[i,j] × 2`, the agency could hand over only the empty formula rather than the actual resulting values!

#### B. Misplaced "Understandability" Clause in Article 3
Taiwan's Article 3 states *"messages... understandable by reading, viewing, listening, or with technical/auxiliary methods"* (`得以讀、看、聽或以技術、輔助方法理解`). The research exposes a fatal drafting flaw (`P0156–P0160`):
- **"Existence of information"** (Stage 1) and **"manner of providing information"** (Stage 2) are distinct.
- Placing "understandability" inside Stage 1 lets agencies avoid rendering information understandable—allowing them, in principle, to hand over **raw `0/1` binary bits**, **coded tables**, or **internally encrypted records** without violating the statute!

**Table 1: Encryption Example and Intelligibility Comparison (from `constitutional_petition.docx`)**

| Original Meaning | 你 (You) | 行政法院 (Admin. Court) | 法官 (Judge) | 卡好 (Better!) |
|---|---|---|---|---|
| **Stored encrypted form** | *(opaque meme/image cipher)* | *(opaque meme/image cipher)* | *(opaque meme/image cipher)* | *(opaque meme/image cipher)* |
| **Understandable to ordinary person?** | No (否) | No (否) | No (否) | No (否) |
| **Ordinary person's literal perception** | Confused man / Nick Young | Hairy humanoid / Chewbacca | Man with microphone / Master Miao-Chan | Grimacing face / Joker |

*(Note: The source `.docx` embeds four illustrative image ciphers in Row 2 of Table 1.)*

#### C. Entropy Principle: Processing Does Not "Create Information Out of Thin Air"
Responding to the court's misconception (`P0264`, `P0267–P0268`), the research notes that under information theory, **entropy/information content in a given dataset is fixed**. Querying, joining, compressing, decoding, or computing statistics merely **extracts or re-represents** information already latent in the held data—it does *not* conjure new facts out of thin air. Conversely, statistics cannot manufacture missing variables (e.g., family income cannot be inferred from residential district averages).

#### D. Comparative Law & Precedents Recognizing Processing Duties
- **Canada ATIA §4(3)**: Expressly deems **any record that can be produced from a machine-readable record** using computer hardware/software and technical expertise normally used by the institution to be a record under its control.
- **Canada *Yeager v. Correctional Service of Canada* (2003 FCA 30)**: Professor requested a **codebook**; recognized as within access rights.
- **UK *Common Services Agency v. Scottish Information Commissioner* ([2008] UKHL 47)**: De-identified/harder-to-reidentify processed statistics remain held information.
- **UK *Home Office v. Information Commissioner and Ian Cobain* (EA/2012/0129)**: Statistical data derived from held records does not constitute "creating new information."
- **IACtHR *Claude Reyes et al. v. Chile* (2006)**: Ordered disclosure of structured/aggregated facts.

### 4. Policy & Legislative Recommendations
- Move the `"understandability"` requirement **out of the definition of information (Stage 1)** and place it as an **affirmative agency duty at the provision stage (Stage 2)**—including mandatory **decoding (providing codebooks/schemas), decryption (absent legitimate secrecy), and human/machine-readable output**.
- Adopt a statutory clause modeled on **Canada ATIA §4(3)**: any data/report/statistic/table producible from existing databases using normal agency hardware, software, and expertise must be treated as **held information**.
- Explicitly include **de-identification/pseudonymization** and **accessibility conversion** (CRPD Art. 21) within the agency's statutory processing duty.

### 5. Source Index & Key References
- **Paragraphs**: `P0073–P0080`, `P0129–P0133`, `P0141`, `P0156–P0183` (*Table 1*), `P0202–P0204`, `P0251–P0252`, `P0264`, `P0267–P0268`
- **Footnotes**: `FN8`, `FN9`
- **Key Authorities**: Canada ATIA 1985 §4(3); *Yeager v. Correctional Service of Canada* (2003); *Common Services Agency v. Scottish Information Commissioner* (2008); *Home Office v. Information Commissioner and Ian Cobain* (2012); *Claude Reyes et al. v. Chile* (2006); Shannon (1948); iThome (2008); Chen, Cheng & Chung (2005).

---

## 繁體中文

### 1. 爭議點與問題意識

當公部門將資料分散儲存於正規化資料庫、將社會事實編碼為數字代碼（如系所 `01`、`02`）、將入學年度內嵌於學號中、以原始二進位 `0/1` 儲存或自行加密時，機關能否以「**沒有處理義務**」規避公開？本題係本研究最具原創性與技術深度之核心論點。

### 2. 與 RTI Rating 指標之關係

- `indicators.xlsx` 中**無直接獨立對應指標**。
- *部分交錯*：Indicator 5（形式範圍）、Indicator 17（無障礙需求）、Indicator 34（分離原則）。惟指標體系並未直接規範**資料庫查詢串連、提供編碼簿／解碼、解密、輸出公式運算結果，以及將「可理解性」自存在要件移置提供階段義務**。

### 3. 研究發現、主張與論證

#### A. 「無處理義務」於現代資料庫下摧毀資訊公開
- **資料庫正規化（`FN8`）**：現代關聯式資料庫透過 **unique key / foreign key**（如學號）避免重複儲存。申請人無法索取具可連結性之 unique key（隱私限制），無 key 又無法自行 join；但向機關請求已串連、去識別化或統計後之資料集時，機關卻抗辯「無處理義務」。
- **內嵌／非結構化資料**：例如x抗辯「入學年度」內嵌於「學號」中而不存在，卻同時以隱私為由拒絕給學號、以無處理義務為由拒絕抽取出入學年度。
- **欠缺編碼簿（codebook）之代碼**：僅提供 `1`/`2`（性別）或 `01`/`02`（系所）等機械代碼而無對照表，等同無用資訊。
- **公式與實質內容分離**：若試算表 A 定義 `A[i,j] = B[i,j] × 2`，狹隘解釋下機關竟可只給「空心公式」而非運算結果。

#### B. 第 3 條「可理解性」條文位置錯置
政府資訊公開法第 3 條將「得以讀、看、聽或以技術、輔助方法理解」放在前階段「資訊存在與否」定義中，混淆了**「資訊存在」**與**「資訊提供方式」**兩階段（`P0156–P0160`），致使機關得合法提供人類無法理解之 **0/1 數位訊號**、未解碼代碼或**加密資料**。

**表 1：加密範例及理解可能對照表（摘自 `constitutional_petition.docx`）**

| 原意 | 你 | 行政法院 | 法官 | 卡好 |
|---|---|---|---|---|
| **加密後儲存為** | *（原文嵌入加密迷因圖像）* | *（原文嵌入加密迷因圖像）* | *（原文嵌入加密迷因圖像）* | *（原文嵌入加密迷因圖像）* |
| **一般人是否可理解原意？** | 否 | 否 | 否 | 否 |
| **一般人之理解** | 黑人問號／Nick Young | 長毛人形動物／Chewbacca | 用麥克風講話的人／妙禪 | 面貌猙獰的圖像／Joker |

#### C. 熵（Entropy）原理：處理資料並非「無中生有」
駁斥法院將程式查詢與統計誤解為「創造新資訊」（`P0264`, `P0267–P0268`）：給定集合之資訊量／entropy 固定，檢索、串連、壓縮、解碼或統計僅係**汲取或轉換既有資訊之表徵形式**，絕非無中生有。反之，若根本缺乏原始變數（如無個別家庭所得），統計學也無法變出不存在之資訊。

#### D. 比較法與判決先例
- **加拿大 ATIA §4(3)**：明文將機關得以一般硬體、軟體與技術人員自機器可讀紀錄**再生產（produce）**之紀錄，視為受控制之紀錄。
- **加拿大 *Yeager v. Correctional Service of Canada* (2003 FCA 30)**：肯定請求提供**編碼簿（codebook）**。
- **英國 *Common Services Agency v. Scottish Information Commissioner* ([2008] UKHL 47)**：提高去識別化強度之處理後資料仍屬持有資訊。
- **英國 *Home Office v. Information Commissioner and Ian Cobain* (EA/2012/0129)**：統計數據僅將原有資訊以另一形式呈現。

### 4. 政策與修法建議
- 將「可理解性」自第 3 條定義**移至後階段「提供義務」**，明定機關應負**解碼（附編碼簿／schema）、解密（無正當機密時）與輸出人類／機器可讀結果**之義務。
- 參採**加拿大 ATIA §4(3)** 增訂機器可讀資料庫之**查詢、串連與再生產義務**。
- 明文確認**去識別化／假名化**與**無障礙格式轉換**（CRPD 第 21 條）均屬法定處理義務。

### 5. 來源索引與主要參考文獻
- **對應段落**：`P0073–P0080`、`P0129–P0133`、`P0141`、`P0156–P0183`（表 1）、`P0202–P0204`、`P0251–P0252`、`P0264`、`P0267–P0268`
- **對應註腳**：`FN8`、`FN9`
- **主要引用**：詳見上方英文版 Section 5。

---

## Full References / 完整參考文獻

1. 政府資訊公開法（Freedom of Government Information Law），全國法規資料庫。https://law.moj.gov.tw/LawClass/LawAll.aspx?pcode=I0020026
2. Access to Information Act, R.S.C., 1985, c. A-1 (Canada). https://laws-lois.justice.gc.ca/eng/acts/a-1/
3. *Yeager v. Correctional Service of Canada*, 2003 FCA 30, 299 N.R. 352 (Federal Court of Appeal, Canada 2003). https://decisions.fca-caf.gc.ca/fca-caf/decisions/en/item/32378/index.do
4. *Common Services Agency v. Scottish Information Commissioner*, [2008] UKHL 47 (House of Lords, U.K. 2008). https://publications.parliament.uk/pa/ld200708/ldjudgmt/jd080709/comm-1.htm
5. *Home Office v. Information Commissioner and Ian Cobain*, EA/2012/0129 (First-tier Tribunal, U.K. 2012). http://informationrights.decisions.tribunals.gov.uk/DBFiles/Decision/i669/20120208%20Decision%20EA20110112&3.pdf
6. *Claude Reyes et al. v. Chile*, IACHR Series C No. 151 (Inter-American Court of Human Rights 2006). http://www.corteidh.or.cr/docs/casos/articulos/seriec_151_ing.pdf
7. Shannon, C. E. (1948). A mathematical theory of communication. *Bell System Technical Journal*, 27(3), 379–423. https://doi.org/10.1002/j.1538-7305.1948.tb01338.x
8. United Nations. (2006). *Convention on the Rights of Persons with Disabilities (CRPD)*, Art. 21. https://www.un.org/development/desa/disabilities/convention-on-the-rights-of-persons-with-disabilities/article-21-freedom-of-expression-and-opinion-and-access-to-information.html
9. iThome（2008）。為何使用資料庫儲存資料時，需要先執行正規化？ https://www.ithome.com.tw/node/47440
10. 陳正義、程啓正、鍾文峰（2005）。《資料庫系統與應用實務》。全華科技圖書公司。
