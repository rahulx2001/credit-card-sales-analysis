# Credit Card Sales Analysis — Presentation Transcript

Timestamped presentation transcript for [`Credit_Card_Sales_Analysis_Presentation.mp4`](./Credit_Card_Sales_Analysis_Presentation.mp4). Source dashboard: [Market Insights — Tableau Public](https://public.tableau.com/app/profile/neha.savant/viz/BC_Dashboard/MarketingDashboard) (*neha.savant / Tableau Public*).

## 00:00:00 | Credit Card Sales Analysis

The supplied Tableau dashboard reports 247.6 million in spend, with 92 percent of its displayed channel share attributed to Web. This presentation examines where that spending is concentrated, how monthly totals change, and what the forecast can support. The source is the published Market Insights dashboard. Its historical spending view covers September 2019 through February 2020.

## 00:00:25 | Start with the headline measures

First, the headline cards show 500 cards, a volume of 10,000, and spend of 247.6 million. The customer panel separately reports 480 active customers and 2 dormant customers. Those are different populations, so I do not treat 500 cards as 500 customers. The dashboard does not identify a currency beside these figures, so I retain its displayed units. Spending also should not be interpreted as bank profit.

## 00:00:55 | Spending is concentrated in Web

The Transaction Spread panel reports Web at 92 percent and 228.1 million. The iOS User category contributes 5 percent, or 12.7 million. Android User contributes 3 percent, or 6.8 million. The legend elsewhere separates Web only, Web plus iOS, and Web plus Android. These category definitions matter when comparing panels. The practical finding is concentration: the Web-related customer journey deserves close attention in any service improvement test.

## 00:01:27 | February is below the November peak

Now the Monthly Spend panel shows November 2019 at 42.7 million, the highest displayed monthly total. February 2020 is 39.2 million, the lowest. Using those rounded labels, February is approximately 8.2 percent below November. That is a comparison of monthly totals. November and February have different numbers of days, so daily spending should be checked before drawing a demand conclusion. I use this monthly panel rather than reading an upward area shape as proof of monthly growth.

## 00:01:59 | Separate portfolio scale from customer intensity

The first stacked bar panel compares card families. Premium has the largest total spending bar, followed by Gold, then Platinum. The second panel groups customers differently: Diamond has the largest total, followed by Gold, then Platinum. Web only forms the largest colored portion in each group. These are total spending comparisons. A larger total does not establish higher spending per customer, because group sizes may differ. I would add customer counts and spending per customer before choosing a targeted offer.

## 00:02:30 | Read the active-customer matrix carefully

The active customer table adds a second perspective. In February, it shows 299 Web-only customers, 85 Web plus iOS customers, and 14 Android User customers. The Web plus iOS group moves from 83 in September to 85 in February. These are active counts by group and month. A retention rate would additionally require a clearly defined starting cohort and customer-level follow-up. The matrix alone does not establish why activity changed.

## 00:03:00 | Keep forecast values separate from actuals

The weekly trend panel also includes a forecast. At the right edge, the Web-only forecast is labeled about 5.3 million for the week of March 1, 2020. The colored ranges show uncertainty around the predictions. This is a historical forecast displayed in the workbook, rather than a forecast for the current date. It predicts spending, not an approved credit limit. Before using it for planning, I would check the model settings, interval level, and performance against later observed values.

## 00:03:30 | Demonstrate the linked Tableau views

Here is a short navigation demonstration using the actual Tableau view. I move to a monthly bar and select it to narrow the linked charts to that period. The selection changes the chart context, which helps compare the spending mix within a month. The headline cards can remain at the overall level, so I check the scope of each view before comparing numbers. I then reset the workbook to return to the full historical view.

## 00:03:54 | Turn the findings into measurable tests

My first recommendation is to prioritize Web journey reliability, given the reported 92 percent channel share. Track checkout failures and completed spending. Second, test app onboarding with a comparison group, and measure incremental activity rather than downloads alone. Third, investigate the lower February total by day, channel, and card family before attributing it to seasonality. For each test, define the audience, success measure, and review period in advance. The forecast should support scenario planning alongside observed results.

## 00:04:28 | State the evidence and the limits

Finally, the supplied public view restricts data export, so this analysis uses its visible labels and native interactions. I have not audited the original source cleaning. The view also does not show credit limits, outstanding balances, payment due dates, or repayment history. Those fields are needed for the credit utilization and payment risk parts of the wider brief. The main findings here are Web concentration, a lower February spending total than November, and a historical forecast that needs uncertainty context. Thank you.
