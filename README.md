# -sunrise-48-hour-ai-challenge-
Multi-LLM prompt engineering audit &amp; hospital operations lab (ChatGPT, Gemini, Claude) covering clinical literature verification, bilingual pre-op patient letters (R-T-C-F-C), few-shot complaint triage, and a 10-machine dialysis unit financial feasibility model with PMNDP/PM-JAY sensitivity analysis.
# Hospital Operations AI Audit & Prompt Engineering Lab (Missions 1–4)

A structured MBA Healthcare Management evaluation comparing **ChatGPT**, **Gemini**, and **Claude** across four hospital operations workflows—combining prompt engineering frameworks (**Zero-Shot**, **R-T-C-F-C**, **Few-Shot**, and **Chain-of-Thought**), primary-source clinical verification, and Excel-based financial modeling for **Sunrise Hospital**.

---

## Repository Contents

| File | Description |
| :--- | :--- |
| `AI_Diary_and_Missions_1_to_4_Audit_2.xlsx` | 4-tab Excel audit workbook containing the 12-entry AI Diary, dynamic Dialysis Unit Financial Model with occupancy & PM-JAY sensitivity charts, Complaint Triage framework, and PubMed/PMC citation audit. |
| `Note_to_Dr_Bedi.pdf` | One-page executive board memo summarizing overall AI reliability (3.5/5), operational wins, verified hallucination catches, and the final investment recommendation for the 10-machine dialysis unit. |
| `README.md` | Project overview, prompt engineering methodology, verified findings, and deliverable documentation. |

---

## Mission Breakdown & Key Findings

### Mission 1: The Trust Test (Clinical Literature Verification)
* **Task:** Retrieve two peer-reviewed Indian clinical studies on dialysis patient outcomes with full bibliographic details.
* **Audit Method:** Cross-checked titles, author lists, DOIs, sample sizes, and survival figures against **PubMed**, **PubMed Central (PMC)**, and journal archives (*The Lancet Regional Health – Southeast Asia*, *Indian Journal of Nephrology*, and *Peritoneal Dialysis International*).
* **Key Catches:**
  * **ChatGPT** cited a real study (*Karthikeyan et al., 2019*) but fabricated the cohort size (**148** patients claimed vs. **128** actual).
  * **Claude** cited *Hockham et al. (2024)* accurately on metadata and flagged `et al.` on authors, but misstated unadjusted 180-day survival (**71%** claimed vs. **88%** actual; **90%** model-predicted).
  * **Gemini** achieved the highest factual precision across *Hockham et al. (2024)* and *Sankarasubbaiyan et al. (2024)* (203 centers across 22 Indian states).

### Mission 2: The Patient Letter (R-T-C-F-C Zero-Shot Prompting)
* **Task:** Convert a vague pre-operative fasting instruction into a clear, patient-safe bilingual letter (**English + Punjabi / Hindi**) for Dr. Bedi's surgical patients.
* **Framework Applied:** **Role – Task – Context – Format – Constraints (R-T-C-F-C)**.
* **Impact:** Upgraded output quality from **2/5** (unsafe blanket "nothing after midnight" rules) to **4.5–5/5** by separating solid/milk cutoffs (8 hrs), light snacks (6 hrs), and clear water (2 hrs), adding regular medication/diabetes guardrails, and leaving blanks for hospital sign-off.

### Mission 3: The Complaint Pile (Few-Shot Classification)
* **Task:** Triage patient relations complaints into five standard hospital operations categories (`Billing`, `Waiting Time`, `Staff Behaviour`, `Cleanliness`, `Clinical Care`).
* **Impact:** Supplying 3 calibrated boundary examples and a `Needs Review` fallback rule resolved multi-issue overlap (e.g., staff rudeness following a long wait) and standardized category formatting.

### Mission 4: The Dialysis Decision (Chain-of-Thought Financial Feasibility)
* **Case Parameters:** 10 dialysis machines | 3 sessions/machine/day | 26 working days/month | ₹2,500 average private bill | 45% variable cost (₹1,125/session) | ₹6,00,000 fixed monthly cost | ₹1.50 Crore capital setup cost.
* **Verified Financial Outputs:**
  * **Maximum Monthly Capacity:** `780 sessions`
  * **Base Case (70% Occupancy = 546 sessions):** `₹13,65,000` revenue | `₹12,14,250` total cost | **`+₹1,50,750/month` operating profit**
  * **Break-Even Point:** `436.36` (**437 sessions/month**, or **55.94% occupancy**)
  * **Payback Period (at 70% occupancy):** `99.5 months` (**~8.3 years**, pre-tax/interest)
  * **Downside Stress (55% Occupancy = 429 sessions):** **`−₹10,125/month` operating loss**
  * **Policy & Tariff Sensitivity (PMNDP / PM-JAY):** Nearby free BPL / subsidised APL dialysis under **PMNDP** and **₹1,500 PM-JAY** package rates compress pricing power; if more than **~27%** of sessions shift to ₹1,500 reimbursement (or average realization drops below **₹2,224/session**), the unit becomes loss-making even at 70% occupancy.
* **Board Recommendation:** **Go with conditions** (proceed only after validating local non-BPL demand, securing PM-JAY empanelment economics, and locking in ≥65–70% utilization).

---

## Tools & Frameworks Used
* **LLMs Evaluated:** OpenAI ChatGPT, Google Gemini, Anthropic Claude
* **Prompt Engineering Techniques:** Zero-Shot, R-T-C-F-C Structured Prompting, Few-Shot Calibration, Chain-of-Thought (CoT) Financial Verification
* **Analysis & Deliverables:** Microsoft Excel (dynamic formulas & sensitivity charts), PubMed / PMC Primary Literature Audit
```[cite: 1, 2]
