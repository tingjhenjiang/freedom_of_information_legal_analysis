# Q13. Adjudicator Technical Expertise & Final-Instance Procedural Fairness / 救濟者之資訊專業性與最終審程序保障

## English

### 1. Issue Overview

Modern FOI disputes increasingly hinge on **relational databases, datasets, de-identification algorithms, statistical reasoning, and empirical research workflows**. Yet Taiwan's administrative appeal committees (Administrative Appeal Act Art. 52) and administrative courts consist almost exclusively of legal generalists—and the **Supreme Administrative Court** (Administrative Litigation Act Art. 253) may decide final appeals **without mandatory oral argument, judicial clarification (`闡明`), or issue framing (`提示爭點`)**. Does this combination produce unconstitutional surprise rulings and erode the legitimacy of adjudication?

### 2. Relationship to RTI Rating Indicators

- **Partially intersects Indicators 40, 44, and 47; core issues have NO direct indicator**:
  - **Indicator 40** requires professional expertise only for the *independent oversight body*, not *courts*.
  - **Indicator 44** guarantees judicial appeal; **Indicator 47** requires clear procedures and timelines.
  - Neither explicitly mandates (a) **information/data-science expertise for adjudicators/judges**, nor (b) **mandatory oral argument, clarification, and issue-framing in final-instance judicial review** to prevent surprise decisions and silent deletion of party arguments.

### 3. Research Findings, Claims & Arguments

#### A. Why Legal Generalists Cannot Simply "Outsource" Technical Questions to Experts
Invoking **Robert Alexy's (1999, 2003) discourse theory**, rational legal justification requires: freedom from contradiction, consistent predicate use, **linguistic & conceptual clarity**, **empirical truth**, consideration of consequences, **balancing**, role reversal, and analysis of moral genesis. Crucially, *degree of empirical certainty* feeds directly into proportionality balancing. Thus, even with court-appointed experts, adjudicators lacking domain literacy cannot understand basic concepts, judge empirical truth, or balance competing rights properly.

#### B. Eight Empirical Instances of Technical & Legal Failure Documented in the Underlying Cases (`P0235–P0272`)
1. **Unchallenged wrong definition of "information"**: Blindly copy-pasting an earlier unrelated ruling (Taipei High Admin. Court 104 Su No. 1296) without reasoning.
2. **Database illiteracy (Excel/Access myth)**: Citing MS Excel (1,048,576-row cap) and MS Access (2GB file cap) instead of RDBMS/NoSQL/SQL to claim institutional data queries are burdensome.
3. **Unscientific "social welfare maximization"**: Asserting cost-benefit conclusions with zero conceptualization, measurement, or empirical data (Kirchmann, 2019).
4. **Refusing database evidence**: Falsely stating the requester did not move to investigate the database—and ignoring database investigation requests in both cases.
5. **Misunderstanding "dataset" (`資料組`)**: Confusing a tabular dataset with summary statistics, claiming *"databases have no datasets, only tables, views, and stored procedures"* and *"dataset is an ASP.NET term"* (contradicting database textbooks, `FN29`).
6. **Misunderstanding empirical research workflows (*Figures 3 & 4*, hearing transcript `P0259`)**: Confusing raw source data (*input*) with published statistical findings (*output*), suggesting a professor "generated" real student demographics (`gender, enrollment year, high school, admission channel`) by "running a program"!
7. **Internal contradiction in the data pipeline**: Ordering the requester to process data themselves in Case 1 while denying the unique keys needed to join tables in Case 2.
8. **Violating entropy limits**: Claiming in Case 2's appeal ruling that "statistics can overcome missing data" as if statistics can manufacture missing household-income values out of nothing.

#### C. Procedural Defects at the Final Instance: Surprise Decisions & Omitted Claims (`P0270–P0274`)
- **Same-day dismissal & deleted arguments**: In Case 1, a supplemental brief invoking ICCPR General Comment No. 34 arrived **the very same day** the Supreme Administrative Court issued its dismissal—omitting the argument entirely and later dropping the procedural-illegality retrial ground.
- **Retroactive rewriting of lower-court rationale ("surprise ruling")**: Without holding an oral hearing or notifying the parties (`提示爭點`), the final court recast lower rulings from "definition of information" into "budget/cost/resource allocation"—then dismissed the appeal as inadmissible because the appellant had not argued against a rationale that *never existed in the lower ruling*!

#### D. Constitutional Harm
Violates **procedural freedom of expression** (Art. 11), **right to litigation / fair trial and due process** (Art. 16; J.Y. Interpretations Nos. 689, 709, 737, 755, 805), **equality** (Art. 7), and **proportionality** (Art. 23).

### 4. Policy & Legislative Recommendations
- **Mandate multidisciplinary expertise** for both administrative appeal bodies (amending Administrative Appeal Act Art. 52) and specialized FOI panels/adjudicators—requiring **information science, database/data science, and empirical research literacy**, not solely legal credentials.
- **Amend Administrative Litigation Act Art. 253** (and final-appeal procedure rules) so that final-instance FOI appeals require **oral argument, judicial clarification (`闡明`), and advance notice of dispositive issues (`提示爭點`)**, strictly prohibiting surprise shifts in rationale and silent omission of party arguments.
- Consider specialized **information-law courts/tribunals** or technical assessor benches with binding reasoning duties.

### 5. Source Index & Key References
- **Paragraphs**: `P0038`, `P0041`, `P0232–P0277` (*Figures 3, 4, 5* & transcripts), `P0467–P0470`
- **Footnotes**: `FN29`
- **Key Authorities**: Administrative Appeal Act Art. 52; Administrative Litigation Act Art. 253; Tushnet (2014, 2021); Alexy (1999, 2003); Kirchmann (2019); Wu (2012); database textbooks (`P0529`, `P0537`, `P0539`).

---

## 繁體中文

### 1. 爭議點與問題意識

當代政府資訊公開爭議愈發涉及**關聯式資料庫、資料組（dataset）、去識別化演算法、統計推論與實證研究流程**。然而我國訴願審議委員會（訴願法第 52 條）與行政法院清一色由純法律人組成；且**行政訴訟法第 253 條**於最終法律審（最高行政法院）未強制要求**言詞辯論、闡明與提示爭點**。此一制度組合是否製造突襲裁判並掏空救濟正當性？

### 2. 與 RTI Rating 指標之關係

- **部分交錯 Indicators 40、44、47；核心爭點無直接指標**：
  - **Indicator 40** 僅規範*外部獨立監督機構*之專業，未涵蓋*法院*。
  - **Indicators 44、47** 涵蓋司法救濟權與清楚程序，但未直接要求**審理法官之資訊／資料科學專業**，亦未規範**終審強制言詞辯論、闡明與提示爭點義務**。

### 3. 研究發現、主張與論證

#### A. 為何純法律人無法僅靠「專家鑑定」解決問題？
援引 **Robert Alexy (1999, 2003)** 之言說理論（discourse theory），合理實踐論證須符合無矛盾、述語一致性、**語言與概念明確性**、**經驗真實**、考量後果、**權衡**、角色互換等條件；且「經驗上確定程度」直接影響比例原則權衡。欠缺資訊與實證領域知識之審理者，連問題與證據都無法理解，更遑論正確權衡。

#### B. 個案揭露之八大資訊專業與法律缺陷實例（`P0235–P0272`）
1. **沿用錯誤資訊定義**：複製貼上前案（北高行 104 訴 1296）不附理由駁回。
2. **誤解資料庫軟體**：以 MS Excel（列數上限 1,048,576）與 MS Access（單檔 2GB）臆測大型校務系統查詢成本，無視 RDBMS / NoSQL / SQL。
3. **無實證之「社會全體福利最大化」**：未概念化與測量即憑感覺宣稱不公開較有利（Kirchmann, 2019）。
4. **拒絕調查資料庫**：曲解原告已提出之調查證據聲請，兩案均不調查資料庫。
5. **不解「資料組（dataset）」**：誤將資料組等同統計資料，竟單方採信「資料庫沒有資料組，只有資料表、檢視表、預儲程序」及「資料組是 ASP.NET 專有名詞」之說法（`FN29`）。
6. **不解科學研究流程（圖 3、圖 4、開庭錄音 `P0259`）**：混淆「原始資料來源」與「研究分析成果」，竟質疑x學生之「性別、入學年份、高中學校、入學管道」係教授「自己用程式跑出來的」。
7. **資料管線前後矛盾**：第一案命人民自行處理，第二案卻又拒絕提供串連所必備之 unique key。
8. **違背資訊熵（entropy）限制**：稱「統計學可以克服無資料障礙」，無視統計無法無中生有產生缺失變數（如家庭年收入）。

#### C. 最終審程序缺陷：刪除主張與突襲裁判（`P0270–P0274`）
- **同日駁回與刪除主張**：第一案援引公政公約第 34 號一般性意見之補充理由狀送達**同一天**即作成駁回判決，判決書並將該主張刪除，再審亦再度刪除評議違法事由。
- **竄改下級審理由形成突襲裁判**：最高行政法院在**不開庭、未提示爭點**下，將下級審原本關於「資訊定義」之駁回理由重新詮釋為「預算、社會成本與資源配置」，再以當事人未針對該理由爭執為由逕行裁定駁回。

#### D. 憲法侵害
侵害憲法第 11 條（程序面向言論自由）、第 16 條（訴訟權與正當法律程序，參釋字第 689、709、737、755、805 號）、第 7 條（平等權）與第 23 條（比例原則）。

### 4. 政策與修法建議
- 修正訴願法第 52 條及司法審理制度，要求處理政府資訊公開案件之訴願委員與專業法庭／參審人員**兼具資訊科學、資料庫與實證研究專業**。
- 修正**行政訴訟法第 253 條**，於政府資訊公開案件最終審**強制要求言詞辯論、法官闡明與事前提示爭點**，並嚴禁裁判書遺漏／刪除當事人重大主張。

### 5. 來源索引與主要參考文獻
- **對應段落**：`P0038`、`P0041`、`P0232–P0277`（圖 3、4、5 與開庭譯文）、`P0467–P0470`
- **對應註腳**：`FN29`
- **主要引用**：詳見上方英文版 Section 5。

---

## Full References / 完整參考文獻

1. 訴願法（Administrative Appeal Act），全國法規資料庫。https://law.moj.gov.tw/LawClass/LawAll.aspx?pcode=A0030020
2. 行政訴訟法（Administrative Litigation Act），全國法規資料庫。https://law.moj.gov.tw/LawClass/LawAll.aspx?pcode=A0030154
3. 中華民國憲法（Constitution of the Republic of China），全國法規資料庫。https://law.moj.gov.tw/LawClass/LawAll.aspx?pcode=A0000001
4. Tushnet, M. (2014). *Advanced Introduction to Comparative Constitutional Law*. Edward Elgar.
5. Tushnet, M. (2021). *The New Fourth Branch: Institutions for Protecting Constitutional Democracy*. Cambridge University Press.
6. Alexy, R. (1999). My philosophy of law: The institutionalisation of reason. In L. J. Wintgens (Ed.), *The Law in Philosophical Perspectives*. Springer. https://doi.org/10.1007/978-94-015-9317-5_2
7. Alexy, R. (2003). On balancing and subsumption: A structural comparison. *Ratio Juris*, 16(4), 433–449. https://doi.org/10.1046/j.0952-1917.2003.00244.x
8. Kirchmann, J. H. v.（2019）。《法學作為科學之無價值性》[*Die Wertlosigkeit der Jurisprudenz als Wissenschaft*]（謝良駿、卓心雅、鄭景耘、李其陸譯）。元照出版公司。
9. 吳元曜（2012）。以 Robert Alexy 之重力公式檢視大法官釋字第 689 號解釋。《國家發展研究》，11(2)，41–84。
10. 陳正義、程啓正、鍾文峰（2005）。《資料庫系統與應用實務》。全華科技圖書公司。
11. 鍾英明、林峯秀、唐維生（1985）。《檔案設計與資料庫》。松崗電腦圖書資料公司。
12. 李春雄（2014）。《資料庫學習實務》[*Databases in Theory and Practice*]。新文京開發。
