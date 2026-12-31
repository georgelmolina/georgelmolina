# IT View

Three repositories. Each one holds the pipeline, the Power BI model and a README that explains the design decisions and the limitations.

All three run on real company data, published with written permission. Names are pseudonymised, amounts are scaled where the owner required it, and every README says which.

---

### [Concrete Delivery](https://github.com/georgelmolina/concrete-delivery-etl-pipeline)

Two hand typed Excel workbooks reshaped from wide to long, 1,281 customer spellings reconciled to 815, and a deterministic anonymisation that cannot be reversed from the published dataset.

**Start here if you want to see tests.** 65 of them, running in CI across Python 3.11 to 3.13, plus a privacy guard that fails the build if a data file, a spreadsheet, a notebook or an absolute home path is ever committed. Clone it and run `pytest`: no raw data and no credentials needed.

---

### [Consumption and Product Export Preparation](https://github.com/georgelmolina/consumption_and_product_export_preparation)

The bridge between the two concrete projects. It takes the cleaned consumption dataset and the delivery product catalogue, reconciles the product names across both, and exports the two tables that feed the Power BI models.

The consumption dataset records every load produced at the plants it covers, so a product that never appears there was not produced at any of them. The delivery did happen, so it came from a plant outside that coverage. Those rows, 27 products across 764 rows, are recoded P_A → P_A3 and P_B1 → P_B2.

---

### [Consumption](https://github.com/georgelmolina/consumption-data-pipeline)

Six plant exports cleaned by one shared function, 173 free text product names mapped to 108, and a Power BI model that compares every load against the normal range of its own product and its own plant.

**Start here for the modelling.** Anomalies use the interquartile range per group rather than a fixed threshold, and the README documents three design limits honestly, including why a per load severity score was attempted, why it failed, and where the correct fix belongs.

---

### [Income Statement](https://github.com/georgelmolina/income_statement_project)

Four accounting exports with a five level hierarchy inside a single text column, parsed by content rather than by indentation, with every total recomputed from the detail instead of trusted from the source.

**Start here for the data handling.** Money is processed with `Decimal` and rounded half up rather than with floats, accounts are classified by chart of accounts code rather than by name or by sign, and four built in checks stop the pipeline rather than save a P&L that is quietly wrong.

---

<p align="right"><a href="README.md">↑ Back to profile</a></p>
