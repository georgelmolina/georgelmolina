# IT View

Three repositories. Each one holds a README with the pipeline, the Power BI model, the design decisions and the limitations.

All three run on real company data, published partially with a full written permission. Names are pseudonymised, amounts are scaled where the owner required it.

---

### [Concrete Delivery](https://github.com/georgelmolina/concrete-delivery-etl-pipeline)

Two hand typed Excel workbooks reshaped from wide to long, 1,281 customer spellings reconciled to 815, and a deterministic anonymisation that cannot be reversed from the published dataset.

**Start here if you want to see tests.** 65 of them, running in CI across Python 3.11 to 3.13, plus a privacy guard that fails the build if a data file, a spreadsheet, a notebook or an absolute home path is ever committed. Clone it and run `pytest`: no raw data and no credentials needed.

---

### [Consumption and Product Export Preparation](https://github.com/georgelmolina/consumption_and_product_export_preparation)

The bridge between the two concrete projects. It takes the cleaned consumption dataset and the delivery product catalogue, reconciles the product names across both, and exports the two tables that feed the Power BI models.

**Start here for the reconciliation.** The two datasets have different granularity: a delivery row is a daily total per product, customer and worksite, while a consumption row is a single truck load. There is no key that pairs one row with another, so the product name is the only thing they share. That constraint is what forces the rule to classify whole products instead of individual loads, and it is why the result, 27 products across 764 rows, is an approximation rather than a measurement.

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
