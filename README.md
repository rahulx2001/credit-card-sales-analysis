# Credit Card Sales Analysis (Tableau Dashboard Walkthrough & Review)

Analysis of **247.6M** in reported credit card spend across **500 cards**, **10,000 transaction volume**, and **480 active / 2 dormant customers** from **September 2019 through February 2020**, examining channel concentration (`92%` Web), monthly spending trajectories, card-family vs. customer-segment comparisons, weekly forecasting (`March 1, 2020`), interactive view filtering, and data coverage limits using the published Tableau Public **Market Insights** dashboard (*neha.savant / Tableau Public*).

## Video Presentation
- **MP4 in this repo:** [`Credit_Card_Sales_Analysis_Presentation.mp4`](./Credit_Card_Sales_Analysis_Presentation.mp4) (5 min 01 sec, 1920×1080, ~9.0 MB, 24 fps, H.264/AAC with burned-in captions)
- **Subtitles & Transcript:** [`Credit_Card_Sales_Analysis_Captions.srt`](./Credit_Card_Sales_Analysis_Captions.srt) | [`Presentation_Transcript.md`](./Presentation_Transcript.md)
- **Poster Frame:** [`Credit_Card_Sales_Analysis_Poster.png`](./Credit_Card_Sales_Analysis_Poster.png)

![Credit Card Sales Dashboard Walkthrough](./assets/tableau-full-live.png)

---

## 1. Objective & Dashboard Scope
**Goal:** Identify where credit card spending is concentrated, distinguish month-to-month performance shifts from calendar length or population scaling effects, validate what the historical forecast can support, and document missing credit-risk metrics.

- **Published Source:** [Market Insights — Tableau Public](https://public.tableau.com/app/profile/neha.savant/viz/BC_Dashboard/MarketingDashboard) (*attribution: `neha.savant / Tableau Public`*)
- **Historical Coverage:** September 2019 – February 2020, plus a weekly historical forecast horizon for the **week of March 1, 2020**
- **Observations File:** [`data/published_observations.json`](./data/published_observations.json) (transcribed directly from displayed dashboard labels and verified native interactions)

---

## 2. Headline Measures & Definitions (`assets/scene-02.png`)
| Measure | Displayed Value | Scope Note |
| --- | ---: | --- |
| **Cards** | 500 | Distinct from active customer headcount |
| **Reported Volume** | 10,000 | Total reported transaction count |
| **Reported Spend** | 247.6M | Currency unit unspecified in view; represents spend, not bank profit |
| **Active Customers** | 480 | Alongside `2` dormant customers (`482` combined customer statuses) |

Because card counts (`500`) and customer statuses (`480 active`, `2 dormant`) reflect different entities, card-level metrics are kept separate from per-customer metrics throughout the review.

---

## 3. Core Analytical Findings

### Channel Concentration (`Transaction Spread`)
![Channel Concentration](./assets/scene-03.png)

| Channel Category | Spend | Share |
| --- | ---: | ---: |
| **Web** | **228.1M** | **92%** |
| **iOS User** | 12.7M | 5% |
| **Android User** | 6.8M | 3% |

- Note that detailed matrices elsewhere in the dashboard break out `Only Web`, `Web + iOS`, and `Web + Android` separately; aligning category definitions across panels is critical when comparing channel numbers.
- **Operational Takeaway:** With **92%** of displayed spend flowing through Web, checkout reliability and Web conversion stability carry the highest impact.

### Monthly Spending Trend (`September 2019 – February 2020`)
![Monthly Spend Comparison](./assets/scene-04.png)

| Month | Reported Spend |
| --- | ---: |
| **Sep 2019** | 41.9M |
| **Oct 2019** | 42.3M |
| **Nov 2019** | **42.7M** *(Peak)* |
| **Dec 2019** | 40.2M |
| **Jan 2020** | 41.2M |
| **Feb 2020** | **39.2M** *(Low)* |

- Using displayed rounded labels, **February 2020 (`39.2M`) is ~8.2% below the November 2019 peak (`42.7M`)**. Because November (30 days) and February (29 days in 2020) have different day counts, daily spend rates should be checked alongside monthly totals before attributing the dip to demand seasonality.

### Card Family vs. Customer Segment Breakdown & Active Cohort Matrix
- **Card Familywise Digital Spend:** `Premium` accounts for the largest total spend bar, followed by `Gold`, then `Platinum`, with `Only Web` representing the largest component in every card family.
- **Customer Segmentwise Digital Spend:** `Diamond` leads total spend, followed by `Gold` and `Platinum`. Because group sizes are not shown beside these bars, higher total spend does not automatically imply higher spend per customer.
- **Active Customer Cohort Counts (`Feb 2020`):** `299` `Only Web`, `85` `Web + iOS` (up from `83` in Sep 2019), `44` `Web + Android`, `25` `iOS User`, and `14` `Android User`. These are monthly active counts rather than cohort retention curves.

### Weekly Forecast & Interactive Drilldown
- **Weekly Forecast (`assets/scene-07.png`):** Displays a **`~5.3M` `Only Web` point forecast** for the **week of March 1, 2020** with shaded uncertainty bounds. This represents historical spend projections rather than approved credit limits and requires back-testing against actual March outcomes before operational planning.
- **Linked Tableau Navigation (`tableau-november-selected.png`):** Filtering to **Nov 2019 (`42.7M`)** narrows channel spend to `Web` (`39.6M`, `92%`), `iOS User` (`2.4M`, `6%`), and `Android User` (`0.7M`, `2%`) across `465 active` / `2 dormant` customers, `484` cards, and `1,727` volume—while highlighting which headline KPIs can stay static vs. contextual during exploration.

---

## 4. Recommendations & Evidence Boundaries (`assets/scene-09.png`, `assets/scene-10.png`)

### Actionable Test Plan
1. **Protect Web Reliability (`92%` spend share):** Monitor checkout failures alongside completed spend to safeguard the dominant revenue channel.
2. **Test App Onboarding With Control Groups:** Measure incremental spending impact across `iOS` and `Android` segments rather than optimizing for app installs alone.
3. **Decompose February Performance (`39.2M`):** Review February by day, channel, and card family before treating the lower monthly figure as a seasonal pattern.

### Evidence Boundaries & Data Gaps
- Because the published Tableau Public view restricts raw data/workbook export, analysis relies strictly on visible dashboard labels and native interactions without auditing upstream ETL cleaning.
- **Credit Risk Fields Not Available:** **Credit limits, outstanding balances, payment due dates, and repayment history** are not displayed in the published view and are documented as explicit data requirements needed before computing credit utilization or delinquency risk.

---

*Attribution: Original Tableau Public dashboard published under `neha.savant / Tableau Public` (`Market Insights`).*
