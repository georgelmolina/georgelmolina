# Business View

Three projects built on real company data from a ready mix concrete group. Each one starts with the business problem, says what changed, and ends with what the figures are and are not.

<a id="top"></a>

<a href="#cd"><b>🧱 Concrete Deliveries</b></a> · <a href="#is"><b>📒 Income Statement</b></a> · <a href="#co"><b>🪨 /💧 Consumption</b></a>

---

<a id="cd"></a>

## 🧱 Concrete Deliveries

<a href="#cd-the-situation-before">The situation before</a> · <a href="#cd-what-changed">What changed</a> · <a href="#cd-four-things-the-data-showed">Four things the data showed</a> · <a href="#cd-what-this-cost-and-what-it-needs">What this cost, and what it needs</a> · <a href="#cd-what-these-figures-are-and-are-not">What these figures are and are not</a>

**The question this answers:** what did we deliver, to whom, where, from which plant, and what does that tell us about where the money actually comes from.

| Records | Volume | Customers | Worksites | Products |
|:-:|:-:|:-:|:-:|:-:|
| 9,012 | 154,731 m³ | 762 | 2,142 jobs | 109 |

*The amounts in euros calculated here are based on €100 per m³, regardless of the product.*  
<sub> Period 2024–2025. One record is a day's total for one job, one product and one plant — not a single load, which the source never separates out. Volume is concrete products; a further 292 t of aggregates is recorded by weight and excluded. </sub>

---

<a id="cd-the-situation-before"></a>

### The situation before

Every load produces a paper delivery note, typed by hand into one Excel file every two or three days. That file is the company's only digital record of what it has sold, and it sits on one computer.

The questions are constant and they matter, but there is only one way to answer them: ask the administrator, by phone or in person, during office hours. So the real cost is the time, it is that people stop exploring and settle for the one number they already know how to ask for.

The spreadsheet cannot compare plants, split a customer by job, rank products by volume, or follow a site over its life. Each one means redoing the work by hand.

*I worked with the original export. This screenshot keeps its exact structure, layout and colours, but the account names and every figure have been replaced with placeholder values for privacy.*

![The office spreadsheet: one sheet per month, one column per day, customer and worksite names typed by hand](assets/concrete_delivery_before_excel.png)

<a id="cd-what-changed"></a>

### What changed

The same data, restructured so that anyone can ask their own questions. Four views:

| View | The question it answers |
|:--|:--|
| **Products** | What do we actually sell, in what volume, from which plant, and when |
| **Customers** | Who is the business, how concentrated is it, and how is each account evolving |
| **Worksites** | What went to a given job, at what rate, over how long |
| **Map** | Where the jobs are. Design proposal only: the company records no coordinates |

Every view filters to a single day and drills back up to the full two years.

![The customers page of the Power BI model: volume by customer, with the volume bands and the date filter](assets/customers_page.png)

<a id="cd-four-things-the-data-showed"></a>

### Four things the data showed

#### 1. The customer base is far more concentrated than it looks

671 of 762 customers take less than 10 m³ a month. Together they are **15.6% of volume, around €2.4M over two years**. That is roughly **€3,600 per customer**, for the whole two years.

One single customer is **15.8%, around €2.4M on its own approx**.

Eighty eight percent of the customer list is worth the same as one client. That is not an argument for dropping the small accounts, but it is an argument for knowing exactly who the other twelve percent are, and for understanding what the loss of one of them would actually cost.

#### 2. Half the catalogue does not move

109 products are on file.

- **10 products** cover **75%** of volume, around **€11.6M**.
- **20 products** cover **91%**.
- **46 products**, 42% of the catalogue, moved **under 50 m³ each** across two years. Between all of them, 0.6% of the total: around **€93,000**, which is roughly **€1,000 per product per year**.

Every product on file carries a cost: formulation, silo space, training, the chance of a mistaken load. Forty six entries that each bring in about a thousand euros a year is worth a conversation with production about which of them still earn their place.

#### 3. The valuable customers are the ones who use more than one plant

**84% of customers**, 641 of them, only ever load from a single plant. Together they are **35.5% of volume**, around **€5.5M**, which averages **€8,600 per customer** over two years.

The **121 who use two or more plants** are **64.5%**, around **€10M**, which averages **€82,000 per customer**.

#### 4. The business grew while most of its customers left

Volume rose from 74,315 m³ in 2024 to 80,417 m³ in 2025, around €610,000 more at €100 per m³. Over the same two years the active customer count fell from 536 to 448.

Only 222 of 2024's 536 customers bought again in 2025. On its own that is a 41% retention rate, which would be alarming. Split by size, it is a different story:

- The 84 customers who took 10 m³ a month or more in 2024 were 84% of that year's volume, around €6.3M. 71 of them came back: 85%.
  
- The 452 who took less were 16% of volume, around €1.2M. 151 came back: 33%. The churn is almost entirely in the tail, where the money is not. Of the 314 customers who did not return, 301 came from the small group. The 13 larger accounts that were lost took 2,684 m³ with them, around €268,000.Real, but a fraction of the €610,000 the year gained.

Meanwhile 226 new customers appeared in 2025, more than replacing the 314 who left in count, and the 222 who stayed delivered 86% of the year's volume.

Two things follow.  
- First, this is a business with a stable core and a revolving edge: the small accounts are one-off jobs, a slab or an extension and they were never going to repeat. Chasing them with retention effort would be spending on a pattern that is structural, not a leak.  

- Second, the list of accounts worth defending is short enough to name: 84 customers, averaging 745 m³ a year each, around €74,500. Losing one of them costs roughly what thirty small accounts bring in.

That is a commercial priority the spreadsheet could never produce, because it needs the same customer tracked across two years, grouped by size, and the office file has neither grouping nor a view across months.

<a id="cd-what-this-cost-and-what-it-needs"></a>

### What this cost, and what it needs

Built from the data the company already has. No new software, no new process at the plants, no change to how the office works.

To go further, two things would have to change at the source:

1. **A unique number for every customer and every worksite**, assigned when the delivery note is written. Today a site is named after its town, so different jobs in the same town merge into one, and a single company appears under several spellings. An identifier fixes both at the source instead of patching them afterwards.  
2. **The same customer and worksite names in the plant software and in the office file.** Once those agree, the reporting can read the plants directly and stop depending on a spreadsheet typed by hand two days late.

<a id="cd-what-these-figures-are-and-are-not"></a>

### What these figures are and are not

Said plainly, because a number used for a decision should come with its limits:

### What these figures are—and what they are not

To put it simply—and keeping in mind that any data used for decision-making should be viewed alongside its inherent limitations—please note the following:

- **Figures in euros represent volume valued at a fixed price of €100/m³.** While useful for visualizing relative scale, these do not equate to actual invoiced revenue. For a more precise analysis, please refer to the **📒 Income Statement** project. This fixed price smooths out actual price variations; for instance, high-end self-leveling products command higher prices, while aggregates are measured in tonnes rather than cubic meters (m³). Percentages, however, remain unaffected.
- **This is a static "snapshot," not a real-time system.** It is a one-time data extraction from office files and does not update automatically.
- **Data was manually entered from paper documents.** The accuracy of these figures depends on the precision of the administrative department’s transcription. There is no secondary digital source available for cross-verification.
- **Projects in the same location may appear grouped together.** Data is calculated by client and project site; while this distinguishes between different clients, it does not separate two distinct projects carried out by the same client in the same location.
- **Intensity (daily m³) can be misleading for short-term projects.** Since 57% of projects received concrete on a single day, their "daily rate" is effectively the total volume supplied. Consequently, this metric should be interpreted in the context of the project's total duration.
- **The entity that invoiced each supply is an estimate, not an explicitly recorded data point.** The originating plant is known with certainty; some records were tagged by the office, while others were determined by cross-referencing consumption records. Any breakdown by company should be interpreted with this caveat in mind.
- **The second company listed relates to a single product from a single plant:** this concerns a high-end self-leveling compound (anhydrite) sold to three clients, with a total volume of 279 m³ distributed over 34 days of activity within a two-year period. Therefore, any comparison between the two companies is, in effect, a comparison between one of them and a very specific product line.
- **It is not possible to distinguish between two plants located in the same area,** as the original source does not record which of them carried out the loading.
- **Client and project names have been replaced with pseudonyms** throughout the published material. The volumes, dates, products, and plants remain unchanged.

---

<sub>*Based on real delivery records from a ready mix concrete group, published with the company's permission. A portfolio project, not a system deployed at the company.*</sub>

<p align="right"><a href="#top">↑ Back to top</a></p>

---

<a id="is"></a>

## 📒 Income Statement

<a href="#is-why-this-existed-as-a-problem">Why this existed as a problem</a> · <a href="#is-the-situation-before">The situation before</a> · <a href="#is-what-changed">What changed</a> · <a href="#is-four-things-the-accounts-showed">Four things the accounts showed</a> · <a href="#is-what-this-cost-and-what-it-needs">What this cost, and what it needs</a> · <a href="#is-what-these-figures-are-and-are-not">What these figures are and are not</a>

**The question this answers:** where does every euro of turnover actually go, in each of the two companies, and what does the group figure hide.

| Net turnover | Companies | Accounts | P&L categories | Period |
|:-:|:-:|:-:|:-:|:-:|
| €15.3M | 2 | 93 | 14 | 2024–2025 |

---

<a id="is-why-this-existed-as-a-problem"></a>

### Why this posed a problem

Three individuals own both companies within the group and also serve as their legal directors. Under Spanish commercial law, these individuals must personally sign the annual financial statements each year, and they bear individual responsibility for understanding the content of what they sign.

Only one of these three individuals works in the office and is responsible for day-to-day accounting. The other two manage the quarry and the concrete plant. Nevertheless, all three sign the same documents and assume the same legal responsibility.

<a id="is-the-situation-before"></a>

### The situation before

- The accounts were reviewed on **printed statements**, one per company and per year, **reprinted at least twice a month**: either to look at a different set of months, or to start a clean copy for new handwritten notes.
- Paper cannot compare two years, group a few months, or put both companies side by side. Each of those questions meant another printout.
- Any question about a figure, what a category includes, why it adds up to that total, what the number was for a given period, meant going to the accountant or the office partner and waiting.

The real cost was the time and the **dependency**: two of the three owners could only see their own business through a third person.

*I worked with the original export. This screenshot keeps its exact structure, layout and colours, but the account names and every figure have been replaced with placeholder values for privacy.*

![The accounting export: a five level hierarchy crammed into one text column, with twelve month columns across](assets/income_statement_before_excel.png)

<a id="is-what-changed"></a>

### What changed

Three views, with the profit figures visible on all of them, and a free text notes box on each page to replace the notes they used to write on the printouts.

| View | The question it answers |
|:--|:--|
| **Expenses** | Where the money goes. Every expense account ranked by amount and share |
| **Exp / Turnover** | What share of what the company earns each group of costs consumes. The better question for deciding whether a cost is sustainable |
| **Incomes** | Where the money comes from, and how concentrated it is |

![The Exp / Turnover page of the Power BI model: what share of net turnover each cost category consumes](assets/expenses_and_turnover_page.png)

<a id="is-four-things-the-accounts-showed"></a>

### Two examples the accounts showed

#### 1. The group figure hides two different businesses

Staff costs take **9% of turnover in one company and 36% in the other**. Raw materials flip the other way: **57% against 10%**.

The group's **25.1% EBITDA margin** is an average of two cost structures that have almost nothing in common. An average that hides that much is not telling anyone anything useful, and any decision taken on the group number alone is taken half blind.

#### 2. Income depends almost entirely on one source

**96.6% of all income is a single line:** selling the product.

There is no secondary income to cushion a bad year. That is worth knowing before any decision about pricing, capacity or investment.

#### 4. A question for the accountant, not an answer

**"Deferred taxes" (€4**K) ranks above "corporate income tax" (€3**K)** in the expense list. For one of the two companies the corporate tax line almost disappears: around 89% of its tax goes through deferred taxes instead.

That may be a legitimate timing difference or a booking habit. It is flagged as a question, not presented as a finding.

<a id="is-what-this-cost-and-what-it-needs"></a>

### What this cost, and what it needs

Built from four accounting exports the company already produces. No new software, no change to how the accountant works.

To go further, one thing has to change: **automate the extraction**, so the view refreshes without someone exporting files by hand.

<a id="is-what-these-figures-are-and-are-not"></a>

### What these figures are and are not

- **Amounts are scaled.** Proportions, ratios and trends are real. The euro amounts are not. This was a condition of publishing the data.
- **December distorts any partial period.** Corporate tax, inventory adjustments and the bad debt write off are booked once a year, in December. January to November 2025 shows a **25.7% net margin**; the full year shows **19.6%**. Use full years for net income, and read partial ranges as "before tax".
- **Monthly detail only, and no automatic refresh.** A one off extraction.
- **One account label is misleading, the figures are not.** "Other finance costs" is a name the accounting system uses for twelve different accounts: one real cost and eleven income lines. So an income appears on screen under a cost name. Everything is classified by its official account code, never by its name, so the totals are right. Renaming those eleven accounts would mean reprocessing and rechecking the whole model, which is why the name was documented instead of changed.

---

<sub>*Based on real accounting records from two companies, published with written permission signed and stamped by the company. Amounts were scaled and labels identifying third parties were renamed. A portfolio project, not a system deployed at the company.*</sub>

<p align="right"><a href="#top">↑ Back to top</a></p>

---

<a id="co"></a>

## 🪨 /💧 Consumption

<a href="#co-why-this-is-a-business-problem-not-a-technical-one">Why this is a business problem, not a technical one</a> · <a href="#co-the-situation-before">The situation before</a> · <a href="#co-what-changed">What changed</a> · <a href="#co-four-things-the-data-showed">Four things the data showed</a> · <a href="#co-what-this-cost-and-what-it-needs">What this cost, and what it needs</a> · <a href="#co-what-these-figures-are-and-are-not">What these figures are and are not</a>

**One of the question this answers:** which loads, products, plants and days went outside their own normal, and which of them deserve to be looked at first.

| Loads | Volume | Production days | Plants | Products | Materials |
|:-:|:-:|:-:|:-:|:-:|:-:|
| 19,843 | 137,175 m³ | 493 | 3 | 107 | 11 |

Period 2024–2025.

---

<a id="co-why-this-is-a-business-problem-not-a-technical-one"></a>

### Why this is a business problem, not a technical one.

Concrete is dosed to a formula. A load with the wrong amount of cement, aggregate, water or admixture may not reach the specified strength.

The physical check, the Abrams cone test, is a **random sample run by an external company**, not a check on every load. A badly dosed batch that does not coincide with one of those tests passes undetected.

Caught while the concrete is still fresh, the site rejects it and pours again: a cost in time against the project schedule. **Caught after it has cured, there is no correction. The structure has to be demolished.** Cost, delay, and the customer watching it happen.

This adds a layer of review exactly where a random physical test cannot reach: afterwards, across every single load.

<a id="co-the-situation-before"></a>

### The situation before

- **Consumption could only be read on each plant's own computer**, one plant at a time, and only when the plant operator had a gap in production to hand the machine over. The data was never exported.
- **Reading it was slow:** choose dates, generate a report, switch menus for anomalies. So it was only done once something had already gone wrong or was suspected.
- **Routine quality control was a monthly look at a few random loads.**
- **Materials are frequently added outside the configured formula.** The sensors record it. Nobody looks at it. The plant system can raise alarms, but setting them is manual and risky: a mistake there affects live production, so in practice it is not done.

Three plants, three separate computers, no shared view. The data existed. It was unreachable.

*I worked with the original export. This screenshot keeps its exact structure, layout and colours, but the account names and every figure have been replaced with placeholder values for privacy.*

![The raw plant export: three rows per load, repeated headers in the middle of the data, free text product names](assets/consumption_before_excel.png)

<a id="co-what-changed"></a>

### What changed

All three plants in one place, on a copy of the data, so anyone can explore freely without any risk of touching what runs the plant. Three views:

| View | The question it answers |
|:--|:--|
| **3 Metrics · 1 Plant** | What each product really consumes, as a total, an average and a median, plus its share of production |
| **1 Metric · 3 Plants** | The same measure across all three plants at once, so recipe and mix differences show on one screen |
| **Outliers** | Which loads fell outside their own normal, which days to review first, and what exactly deviated, material by material |

**What counts as an anomaly.** Each load is compared against the usual range of **its own product in its own plant**, not against a fixed threshold invented for the whole company. Each plant runs its own catalogue, 84, 54 y 49 products, and the same product can be made with a different cement in a different plant. One shared yardstick would flag normal production and miss the real deviations.

**What to review first.** The dashboard ranks days, not individual loads, across five tiers up to Very High.

A day's score combines two things: how many loads were flagged, and what share of that day's production they represent. Using both avoids two false alarms. 

For example, one flagged load out of five is a quiet day that looks alarming. Ten out of two hundred is a busy day that looks worse than it is.

Nobody reviews every anomaly. They start at the top of the list.

![The outliers page of the Power BI model: flagged loads by day, with the deviation of each material](assets/outliers_page.png)

<a id="co-four-things-the-data-showed"></a>

### Four things the data showed

#### 1. Production is far more concentrated than anyone had measured

**3 products out of 107 are 41% of all volume**, at 16.8%, 14.5% and 9.9%.

Management knew this qualitatively. Nobody had the number. It decides where quality control effort actually pays off, and where to push hardest when negotiating raw material prices.

#### 2. Nearly a quarter of loads carry an anomaly

**22% of loads have at least one material outside its normal range.**

That is not 22% of loads being defective. It is 22% of loads worth a second look, in an operation where previously a handful were checked each month, chosen at random.

#### 3. One product does not fail like the others

** HM-20-B-20 produces around 2.6 flagged materials per affected load** A comparable product with almost the same number of affected loads, 715 against 707, produces around 1.4.

When this one goes wrong, it goes wrong on several materials at once. That is the signature of a systematic dosing problem, not of isolated incidents, and it is a concrete starting point for production.

Across the whole dataset the largest share of anomalies sits in the aggregates: 34.3%, affecting 1,965 of the 4,405 loads that carry any flag. Admixtures come second at 25.8% and cements third at 25.6%. No single family accounts for half, so the aggregates are where to look first rather than where to look only.

#### 4. The same product is made with different cements in different plants

HA-25-B-20 uses around 2,813 tonnes of one cement at one plant and none at another, which uses a different one.

Investigated, this turned out to be a **traceability problem, not a recipe deviation**: it is the same cement type, 42.5 R, but the plant software is not configured to record consistently which silo holds which cement. Worth unifying, both so the figures stay comparable and so an audit reads cleanly.

The plants also turned out not to be interchangeable, though not uniformly. They share one product and little else: HA-25-B-20, the largest product by volume across the company, is in the top three at every plant.

<a id="co-what-this-cost-and-what-it-needs"></a>

### What this cost, and what it needs

It relies on data that the company already possesses. There is no need to install new software at the facilities or alter anyone’s existing workflows; furthermore, it operates on a copy of the data, ensuring there is absolutely no risk to ongoing production.

To move forward, a change must be made at the source: **automating data extraction** so that information is updated automatically, eliminating the need for manual file exports. This would require opening internet ports to allow for remote data access—a task that necessitates a specialized technician.

Built on data the company already had. No new software at the plants, no change to how anyone works, and it runs on a copy, so there is no risk to live production.

To go further, one thing has to change at the source: **automate the extraction**, so the view refreshes without someone exporting files by hand.

<a id="co-what-these-figures-are-and-are-not"></a>

### What these figures are and are not

- **Anomalies are measured against each group's own history, not against a design recipe.** There are no target values in the data, so a recipe that is consistently wrong would look perfectly normal. This finds deviation from habit, not from specification.
- **The score ranks how widespread a day's problem was, not how severe each anomaly is.** Fifteen loads barely outside the range rank above two loads far outside it. Read the detail, not only the ranking. A severity measure is the documented next step.
- **This flags candidates, not verdicts.** A flagged load can be a dosing deviation, or a sensor or recording error. What the data gives you is which load, which day and which material to check first, instead of reviewing hundreds blind.
- **One off extraction, no automatic refresh.**
- **67 identical rows remain.** They look like separate records sharing a date, plant, product and dosing, and cannot be told apart because the delivery note number was dropped during cleaning.

---

<sub>*Based on real production records from a concrete producer, published with the written permission of the company's CEO. A portfolio project, not a system deployed at the company.*</sub>

<p align="right"><a href="#top">↑ Back to top</a></p>

---


