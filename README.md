# Festive-Wear Returns and Wardrobing: Power BI Dashboard

**Suspected wardrobing is 25% of festive-wear returns but about 40% of the loss. A 5-day return window gives the highest net benefit at a ₹300 goodwill cost per wrongly blocked genuine return.**

> **All data in this project is simulated.** The wardrobing pattern was built into the data from stated assumptions, so the project shows a method, not real-world results.

## The problem

During Navratri, some customers buy garba outfits, wear them for the event and return them for a full refund (wardrobing). The seller and the marketplace pay for the refund and reverse logistics, and the item is hard to resell once the festive season ends.

This project estimates how much of the return loss comes from suspected wardrobing, and tests whether a shorter return window would reduce it without blocking too many genuine returns.

## Dashboard

| Overview | Timing and window test | Warehouse and recovery |
|---|---|---|
| ![Overview](page1_overview.png) | ![Window test](page2_window_test.png) | ![Recovery](page3_recovery.png) |

Full export: [wardrobing_analysis.pdf](wardrobing%20analysis.pdf)

## Key findings

- 24.4% of 7,266 orders were returned. Chaniya choli had the highest return rate (31.5%), and COD orders were returned more often than prepaid (27.9% vs 22.9%).
- Suspected wardrobing is **25.0% of returns but 39.7% of net loss** (₹403K of ₹1.01M).
- **₹367,784** was refunded in full on items showing signs of use (QC grade C). Chaniya choli accounts for about half of it.
- Other returns arrive mostly in the first 4 days, while suspected wardrobing keeps arriving through day 10.
- Weekly resale recovery fell from about 78% to 50–55% in the two weeks after the garba nights.

### Return-window test

| Window | Wardrobing caught | Genuine returns blocked | Net benefit at ₹300 |
|---|---|---|---|
| 3 days | 72.9% | 39.5% | ₹139,536 |
| 5 days | 50.1% | 16.6% | **₹146,251** |
| 7 days | 29.1% | 5.9% | ₹87,902 |
| 10 days | 2.3% | 0.1% | ₹8,510 |

Net benefit = wardrobing loss avoided minus (genuine returns blocked × goodwill cost per blocked return). Below about ₹280 per blocked return, a 3-day window is best. Between about ₹280 and ₹720, 5 days is best. Above about ₹720, 7 days is best.

**Recommendation:** pilot a 5-day window on festive wear during peak season, track blocked genuine returns and complaints, and inspect used items (grade C) instead of refunding them in full by default.

## How it was built

1. **Data.** A simulated dataset of 7,266 festive-wear orders (15 Sep to 18 Oct 2026) across 7 categories and 15 cities, with return requests, warehouse QC grades and notes, refunds, reverse logistics cost, resale outcome and recovery value. See [data_dictionary.csv](data_dictionary.csv).
2. **Wardrobing flag.** Suspected wardrobing = QC grade C and a return request after 11 Oct (the assumed start of the garba nights).
3. **Measures (DAX).** Return rate, net loss, wardrobing share, refund leakage, recovery rate, and window-scenario measures driven by a Goodwill Cost what-if parameter.
4. **Dashboard.** Three pages: overview, timing and window test, warehouse and recovery.

## Limitations

- The data is simulated, so the figures show the method and not real-world effects.
- "Genuine returns blocked" is overstated, because the group of other returns includes wardrobing the flag missed.
- Customer behaviour is assumed not to change when the window changes, and the goodwill cost per blocked return is an assumption.

## Related documents

- [Leadership proposal](leadership_proposal.pdf): the business case, policy options, rollout plan and risks.
- [Project write-up](project_writeup.pdf): a two-page summary of the analysis.

## Tools

Power BI (DAX, what-if parameters),Excel.

## Author

Lekha V | [LinkedIn]((https://www.linkedin.com/in/lekha-v-275a2a23a/)) | Bengaluru, India

