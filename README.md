
#  Loan Portfolio Risk Monitor
### A Data Analytics Project — Python · SQL · Power BI

---

> **This is a guided project brief.** Every phase includes a business context, questions to guide your thinking, and instructions on how to build it. Read each section fully before you start writing any code.

---

## Table of Contents

- [Project Overview](#project-overview)
- [Dataset](#dataset)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Phase 1 — Data Discovery & Business Understanding](#phase-1--data-discovery--business-understanding)
- [Phase 2 — Data Cleaning & Preparation](#phase-2--data-cleaning--preparation)
- [Phase 3 — Data Modelling & Metric Computation](#phase-3--data-modelling--metric-computation)
- [Phase 4 — Dashboard Design & Visualisation](#phase-4--dashboard-design--visualisation)
- [Phase 5 — Documentation & Presentation](#phase-5--documentation--presentation)
- [Timeline](#timeline)
- [A Final Note](#a-final-note)

---

## Project Overview

Every lending institution — from commercial banks to microfinance fintechs — faces the same fundamental operational question: **how healthy is our loan book right now?**

A loan book is not static. Borrowers miss payments. Loans age. Risk concentrates in certain customer segments or products without anyone noticing until it becomes a problem. Regulators like the Central Bank of Nigeria (CBN) require banks to classify loans, provision for potential losses, and report portfolio quality on a regular basis. The cost of getting this wrong is not just financial — it is reputational and regulatory.

Internally, credit risk teams, finance teams, and executive management need answers to questions like:

- How much of our portfolio is currently non-performing?
- Which customer segments carry the most risk?
- How has portfolio quality changed over the past 6 months?
- Are we adequately provisioned against expected losses?

In most organisations, answering these questions requires pulling data from a core banking system, transforming it into meaningful metrics, and presenting it in a format that both analysts and executives can act on. That pipeline — from raw data to decision-ready insight — is exactly what you will build in this project.

By the end, you will have built a working analytics solution that mirrors how credit risk and data teams in real banks and fintechs approach portfolio monitoring. Every phase maps to a real function that exists inside a financial institution.

---

## Dataset

**Lending Club Loan Dataset (2007–2011)**
📥 [Download from Kaggle](https://www.kaggle.com/datasets/imsparsh/lending-club-loan-dataset-2007-2011)

> You will need a free Kaggle account to download it. Once downloaded, place the raw file in `data/raw/` and do not modify it.

---

## Tech Stack

| Tool | Purpose |
|------|---------|
| **Python** (`pandas`, `sqlite3`) | Data ingestion, cleaning, transformation, database loading |
| **SQL** (SQLite) | Data storage, schema design, metric computation |
| **Power BI** | Dashboard design and visualisation |

---

## Project Structure

```
loan-risk-monitor/
├── data/
│   ├── raw/                    ← Original download. Never modify this.
│   └── processed/              ← Cleaned outputs from Python scripts
├── scripts/
│   ├── clean_data.py           ← Phase 2: cleaning and transformation
│   ├── load_to_sql.py          ← Phase 3: database setup and data loading
│   └── queries.sql             ← Phase 3: metric queries
├── exports/                    ← CSVs exported from SQL, fed into Power BI
├── dashboard/
│   └── loan_risk_monitor.pbix  ← Phase 4: Power BI dashboard file
├── findings_summary.md         ← Phase 5: key findings and recommendation
└── README.md
```

> Build this folder structure before you start. Organising your work upfront is a professional habit — it is also what makes your project reviewable and reproducible by others.

---

## Phase 1 — Data Discovery & Business Understanding
**Duration: Week 1 | Tool: Excel or any CSV viewer**

### Business Context

Before any analyst writes a single line of code, they must understand the data they are working with. In a real bank, this phase is called *data discovery* or *data profiling*. It typically involves working with the data owner — for example, the Core Banking team — to understand what each field means, how it is populated, and where the data comes from.

Skipping this step is one of the most common reasons analytics projects produce wrong or misleading outputs. In this project, the dataset is your source system. Treat it as if it came from a live core banking application — because structurally, it behaves like one.

### Questions to Guide Your Thinking

Before you open Python, sit with the raw data and ask yourself:

- What does each row in this dataset represent? Is it one row per loan, per payment, or per borrower?
- What is the range of dates covered in the dataset? Are there any visible gaps?
- What does the `loan_status` field tell you about the lifecycle of a loan? What are all the possible values, and what does each one mean in a real banking context?
- Which columns would a credit risk analyst care about most? Which ones are noise?
- How would you define a "bad loan" using only the fields available to you? What is the business logic behind that definition?
- Are there missing values in critical fields? What might explain those gaps — is the data truly missing, or does a blank value mean something specific?
- If this dataset came from a live system, which fields would change over time and which would remain static once the loan is issued?

### How to Build This Phase

Open the dataset in **Excel first — not Python**. Analysts who go straight to code often miss patterns that are obvious when you simply look at the raw data.

Go through each column name. For any column you do not immediately understand, read its definition in the [Kaggle data dictionary](https://www.kaggle.com/datasets/imsparsh/lending-club-loan-dataset-2007-2011). Write your own plain-English description of what it means. This exercise forces comprehension — you cannot build a risk monitor if you do not know what the fields mean.

Once you have a working understanding, write a short **Data Overview note** — no more than one page — covering: what the dataset contains, the time period it spans, the key fields you will use, and your working definition of a non-performing loan based on the available status values.

### ✅ Milestone

You can explain, in plain English and without referring to your notes, what the dataset contains, how a bad loan is identified in this data, and which five columns are most critical to a portfolio risk view.

---

## Phase 2 — Data Cleaning & Preparation
**Duration: Week 2 | Tool: Python**

### Business Context

Raw data from any source system is almost never clean. In banking environments, data quality issues are extremely common — fields populated inconsistently across branches, date formats that differ by system version, percentage fields stored as strings, missing values in columns that should always have data.

The job of a data analyst is not just to analyse — it is to take responsibility for the quality of the data that flows into any report or model. This phase is called *data wrangling* or *ETL preparation* (Extract, Transform, Load). In production systems, this step is automated through scheduled pipelines. You are building it manually so you understand every transformation decision you are making.

Every transformation must be intentional and documented. If you drop rows, you must be able to say why. If you fill nulls with a default value, you must justify that choice. Undocumented data changes are a serious problem in regulated environments — they are the kind of thing that gets flagged in an internal audit.

### Questions to Guide Your Thinking

- Which columns are genuinely needed for a portfolio risk view, and which can be dropped without losing analytical value?
- Where there are missing values in a field you need, what is the right approach — drop the row, fill with a default, or flag it separately? What is the business justification for each choice?
- Date fields often come in as strings. Why does this matter, and what breaks downstream if you leave them as strings?
- Percentage fields like interest rate are often stored as `"13.5%"`. What does Python see when it reads that, and what do you need to do before you can perform calculations on it?
- If you are creating a new column to classify loan risk, what is the exact logic? Write it out in English before you write it in code. That written logic is your business rule — it belongs in your script as a comment.
- After cleaning, how will you verify that your output is correct? What spot checks will you run?

### How to Build This Phase

Write a **Python script** — not a Jupyter notebook. Notebooks are good for exploration, but scripts are what get deployed in real systems. Structure your script with clear sections: imports → load data → drop unnecessary columns → fix data types → handle nulls → create derived columns → export.

Use `pandas` as your primary library. Before doing anything else, run `.info()`, `.describe()`, and `.value_counts()` on your key fields. Read the output carefully — this is your data quality baseline.

When selecting columns, define a `COLUMNS_TO_KEEP` list at the top of your script and use it to filter. This makes your intent explicit and easy to update later.

For the `loan_status` field, build a **Python dictionary** that maps each raw status to a simplified risk category. For example:

```python
STATUS_MAP = {
    "Charged Off": "NPL",
    "Default": "NPL",
    "Late (31-120 days)": "NPL",
    "Late (16-30 days)": "At Risk",
    "In Grace Period": "At Risk",
    "Current": "Performing",
    "Fully Paid": "Closed"
}
```

This dictionary is your business logic. Treat it like a policy document — if the definition of "bad loan" changes, this is where you update it.

Create at minimum two new derived columns:
- `is_bad_loan` — a binary flag (1 = bad, 0 = performing)
- `aging_bucket` — a risk severity category mapped from loan status

Export your cleaned dataset as a new CSV into `data/processed/`. **Never overwrite the original raw file.** In real systems, raw data is sacred — it is your audit trail.

Add a comment block at the top of your script describing what it does, what input it expects, and what output it produces. This is standard professional practice.

### ✅ Milestone

A clean, exported CSV exists with correct data types, no nulls in critical columns, and both derived columns populated. You can open your script and explain, line by line, what every transformation does and why.

---

## Phase 3 — Data Modelling & Metric Computation
**Duration: Week 3 | Tool: SQL (SQLite)**

### Business Context

Once data is clean, it needs a home. In real organisations, transformed data lives in a **database** — not in flat files on someone's desktop. A database gives you structure, queryability, and the ability to share data across systems and teams. It also enforces discipline: you have to define your schema upfront, which forces you to think about how the data is organised.

This phase introduces one of the most important concepts in analytics engineering: the difference between *storing data* and *modelling data*. Storing data means putting rows in a table. Modelling data means designing how those rows are structured so that the right questions can be answered quickly and correctly.

You will also build the metrics that the Power BI dashboard will display. Metrics are not just numbers — they are **business definitions**. "NPL Ratio" means something specific, and that definition must be agreed upon and consistent across the organisation. If two people calculate it differently, the business has a problem. Your SQL queries are where those definitions become concrete and reproducible.

### Questions to Guide Your Thinking

- What should the schema of your database table look like? Which columns are facts (measurements) and which are dimensions (categories used for filtering)?
- What does NPL Ratio mean? How exactly do you calculate it — by count of loans, or by value? When would each be more appropriate?
- PAR (Portfolio at Risk) is a common lending metric. What does it measure, and how is it different from NPL Ratio?
- When calculating monthly disbursement trends, which date field do you use, and why does the granularity of your grouping matter?
- If a business user asks "which loan grade has the highest risk concentration?", what SQL would you write? What does "risk concentration" mean here — count of bad loans, total value at risk, or the proportion of bad loans within each grade?
- How should you structure your queries so that Power BI can consume them directly?

### How to Build This Phase

Use Python's built-in `sqlite3` library to create a local database. Write a script (`load_to_sql.py`) that: creates the database, defines the table schema explicitly (do not let pandas infer column types), and loads the cleaned CSV using `.to_sql()`.

Run this script **once** to set up the database. In real systems, data loading and querying are always separate processes — do not mix them.

Write a separate `queries.sql` file with individual, clearly labelled queries. Every query should have a comment above it explaining what it calculates and what the output represents.

Build queries that answer the following business questions — you decide how to calculate each one:

- What is the total number of loans and the total value of the loan book?
- What percentage of the portfolio, by count and by value, is non-performing?
- How is the portfolio distributed across risk grades?
- What does the aging bucket breakdown look like across the portfolio?
- How has monthly loan disbursement trended over the available time period?
- Which loan purposes carry the highest proportion of bad loans?

Export each query result as a CSV into the `exports/` folder. Name them clearly — for example `metric_npl_ratio.csv`, `metric_aging_buckets.csv`. In a production pipeline, these would refresh on a schedule. For now, you will generate them manually.

### ✅ Milestone

All queries execute without error and return results that make logical sense. You have manually cross-checked at least two metrics against the raw data in Excel. Your `queries.sql` file is clean, commented, and organised.

---

## Phase 4 — Dashboard Design & Visualisation
**Duration: Week 4–5 | Tool: Power BI**

### Business Context

The dashboard is where all your upstream work becomes visible to the people who need to make decisions. But a dashboard is not just a collection of charts — it is a **communication tool**. A well-designed dashboard answers the most important questions at a glance, guides the reader's eye to what matters, and allows them to drill into detail when needed.

In financial services, dashboards typically serve one of two audiences: operational teams who need granular data for day-to-day work, and executive management who need high-level summaries for strategic decisions. Understanding your audience shapes every design decision — what to show, what to hide, how to label things, and what level of detail is appropriate.

For this project, assume your audience is a **Credit Risk Manager** and a **Chief Risk Officer**. The credit risk manager wants to understand the details. The CRO wants the headline numbers and trend at a glance.

### Questions to Guide Your Thinking

- Before opening Power BI, sketch your dashboard on paper. What are the three most important things a viewer should know within the first ten seconds? How will you make those things visually prominent?
- What is the difference between a metric and a dimension? How does that distinction guide what goes into a KPI card versus a bar chart?
- If a credit risk manager wants to view only Grade B loans, how should the dashboard respond? What needs to be connected to what?
- Colour carries meaning in financial dashboards. How will you apply it consistently and meaningfully across your visuals?
- If a KPI card shows "4.2", is that 4.2%, 4.2 million Naira, or 4.2 loans? How will you make sure every number on the dashboard is unambiguous?
- A dashboard that requires a 10-minute explanation to understand has failed. How will you know if yours is genuinely self-explanatory?

### How to Build This Phase

Load your exported CSVs into Power BI using **Get Data → Text/CSV**. Load each file separately. You do not need to create relationships between tables — each visual can reference its relevant table directly.

Build in this order: **KPI cards first, then charts, then slicers.** KPI cards anchor the dashboard — build them first so you have something to orient every other visual around.

Your dashboard must contain:

| Visual | Type | Purpose |
|--------|------|---------|
| Total Loans, Total Book Value, NPL % | KPI Cards | Top-line portfolio health — what the CRO sees first |
| Aging Bucket Distribution | Bar Chart | Where the portfolio is concentrating by risk severity |
| Grade Breakdown | Column Chart | Loan volume and bad loan rate by risk grade |
| Monthly Disbursement Trend | Line Chart | How the portfolio has grown over time |
| Loan Purpose Breakdown | Donut or Treemap | What loans are being used for, and where risk is highest by purpose |
| Grade Slicer | Slicer | Filters all visuals simultaneously |

Format everything consistently. Use one font throughout. Use no more than three colours. Remove all default Power BI chrome that adds no information — unnecessary grid lines, redundant legends, default titles. Every visual must have a clear, business-facing title. Every number must have a unit.

Before calling the dashboard complete, ask someone who has not seen it to look at it for 30 seconds and tell you the three most important things they learned. If they cannot answer clearly, redesign.

### ✅ Milestone

A complete `.pbix` file with all five visuals, one slicer that filters all visuals, consistent formatting, and no unlabelled numbers. Every visual has a clear, business-facing title.

---

## Phase 5 — Documentation & Presentation
**Duration: Week 6**

### Business Context

No piece of work is complete until it is documented and communicated. An analysis that lives only in the analyst's head — or only in a file that no one else can understand — has limited value. Documentation protects the organisation if the analyst moves on. Presentation is how the analyst demonstrates the value of their work and earns trust with stakeholders.

This phase will feel less technical than the others. Do not underestimate it. In most organisations, the quality of your communication determines whether your work gets used or ignored.

### Questions to Guide Your Thinking

- If you handed your project folder to a colleague who had never seen it, could they reproduce your entire pipeline from scratch? What would be missing?
- What are the two or three most significant findings from your analysis? Not observations — findings. A finding includes what you saw, why it matters, and what should be done about it.
- If the CRO asked "should we be worried about this portfolio?", what would your answer be, and what evidence from the dashboard would you point to?
- What are the limitations of this analysis? What additional data or time would make it more accurate or useful in a real banking context?

### How to Build This Phase

Write a `findings_summary.md` file with three sections:
1. **What was built** — one paragraph describing the solution
2. **Key findings** — two or three specific, evidence-backed observations from the data
3. **Recommendation** — one clear, actionable recommendation based on the findings

Write it as if you are sending it to a senior stakeholder — professional, concise, and evidence-based.

Clean your Python scripts. Every logical section should have a comment. Remove all dead code and exploratory print statements. Your scripts should be readable by someone who did not write them.

Update this `README.md` to reflect your actual implementation — include how to run the scripts, in what order, and what each output file contains.

Prepare a **15-minute walkthrough** structured as:
1. Business problem
2. Data and approach
3. Key findings
4. Dashboard demo
5. Limitations and next steps

Practice it once before presenting. You should be able to walk through the technical sections without reading from your notes.

### ✅ Milestone

Project folder is clean and complete. `findings_summary.md` is written. You can present the full project in 15 minutes confidently, and a colleague could reproduce your work from the repository alone.

---

## Timeline

| Phase | Focus | Duration | Tool |
|-------|-------|----------|------|
| 1 | Data discovery & business understanding | Week 1 | Excel |
| 2 | Data cleaning & preparation | Week 2 | Python |
| 3 | Data modelling & metric computation | Week 3 | SQL |
| 4 | Dashboard design & visualisation | Week 4–5 | Power BI |
| 5 | Documentation & presentation | Week 6 | — |

---

## A Final Note

Real-world data systems are built by people who ask good questions before they write code, who document their decisions, and who communicate their findings clearly. The technical skills — Python, SQL, Power BI — are the tools. The thinking is the actual job.

At each phase, resist the urge to move fast. Understand what you are building and why, before you build it. That habit, more than any technical skill, is what separates a good analyst from a great one.

---

*Project guided by [Your Name] · April 2026*
