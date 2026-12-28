# 03 | Bill Analysis and Fully-Loaded Economic Comparison

## 1. Twelve-part bill checklist
1. **Identity and metering boundary:** site, legal entity, utility region, meter/subscription account; mask identifiers unless needed.
2. **Contractual power (kW):** exact bill/contract field; compare against 1,000 kW; record evidence and date.
3. **Maximum demand (kW):** observed billed demand, measurement interval and any excess-demand charge.
4. **Energy consumption (kWh):** total and time-of-use bands (peak, mid-load, low-load/off-peak) for the billing period.
5. **Tariff and consumer category:** industrial/other use, voltage level, seasonal and regulatory classification.
6. **Voltage / connection level:** low/medium/high voltage and corresponding network arrangements.
7. **Energy purchase / commodity charge:** quantity, unit price and the period to which it applies.
8. **Transmission, distribution and network charges:** itemised costs; do not bury them within an energy-only comparison.
9. **Ancillary, capacity, balancing, fuel or adjustment items:** validate current rule, basis and period before modelling.
10. **Taxes, duties and public levies:** separately record VAT, fuel/energy levies or other applicable statutory items.
11. **Credits, penalties and adjustments:** power factor/reactive energy, demand penalties, outage or adjustment credits where shown.
12. **Invoice control:** issue date, due date, days in period, previous balance, arrears, tax base and arithmetic reconciliation.

## 2. Data quality and normalisation
- Compare the same site/metering point, same settlement period, same energy quantity and same tariff conditions.
- For seasonal customers, collect at least 3–12 months; use a full year where production or HVAC seasonality is material.
- Distinguish contracted power from demand and energy.
- Convert kWh to MWh consistently: 1 MWh = 1,000 kWh.
- Align VAT and other statutory charges: include in both scenarios if applicable, and do not treat them as negotiable savings.
- Note whether a line item is fixed, variable, demand-based, energy-based, capacity-based or tax-based.
- State all assumptions, price dates, load shape, forecast volume, exchange product and settlement period.

## 3. Fully-loaded comparison
Build two side-by-side scenarios: **Current supply route** and **proposed route**.

For each route:
- Energy commodity purchase = sum(quantity by period × unit price by period).
- Network charges = transmission + distribution + relevant regulated network components.
- Ancillary/balancing/capacity and fuel adjustments = only those legally applicable and supported by current documentation.
- Taxes and public levies = separate rows, with same tax base where applicable.
- Collateral cost = cash margin, guarantee fee, opportunity cost of blocked funds and required collateral period.
- Settlement/financing cost = due-date profile, prepayment, credit period and late-payment exposure.
- Operational/administrative cost = exchange/retailer service fees, metering/data, reconciliation and internal process costs, if applicable.
- Supplier/trader margin = explicitly disclosed or embedded spread, where available.
- Risk allowance = price volatility, volume deviation, imbalance, curtailment, delivery and counterparty risks.
- **All-in cost** = sum of the above, net of only substantiated credits.
- **Net change** = current all-in cost minus proposed all-in cost.
- **Net saving rate** = net change ÷ current all-in cost, only where the baseline is positive and periods are identical.

Do not present a difference in purchase price as customer savings unless all other applicable cost, collateral, settlement and risk components are included.

## 4. Decision gate
**Go to detailed proposal** only when:
- threshold/eligibility for the specific metering point is evidenced;
- legal supply route and counterparty authority are confirmed;
- load profile and the approved monthly consumption ceiling are understood;
- a fully-loaded comparison shows a credible benefit or non-price strategic value;
- credit, collateral, settlement and operations are acceptable;
- legal and technical owners sign off.

**Hold / request more information** when the bill lacks contractual power, volume history, tariff or supply-route data.

**No-go** when permissions cannot be demonstrated, counterparty/settlement risk is unacceptable, the economics are not better, or critical data is refused.

## 5. Bill analysis output format
| Field | Current | Proposed | Evidence / assumption |
|---|---:|---:|---|
| Contractual power (kW) | | | |
| Maximum demand (kW) | | | |
| MWh by time band | | | |
| Energy unit price | | | |
| Energy purchase cost | | | |
| Network charges | | | |
| Ancillary/balancing/capacity | | | |
| Taxes/levies | | | |
| Collateral cost | | | |
| Settlement/financing | | | |
| Risk/imbalance allowance | | | |
| All-in total | | | |
| Net difference / saving rate | | | |

The workbook's Bill_Analysis tab provides a reusable input structure.