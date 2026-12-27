# consumer-complaint-dashboard

> **A Power BI analytics project using public Consumer Financial
> Protection Bureau (CFPB) consumer complaint data.**

## Project Details

  Field                       Details
  --------------------------- ------------------------------
  **Student Code**            AF05363847
  **Student Name**            V Sakthipriya
  **Training Organization**   Anudip Foundation
  **Course**                  Data Analytics
  **Project Name**            Consumer Complaint Dashboard

## Overview

The **Consumer Complaint Dashboard** analyses consumer complaints
submitted to the US Consumer Financial Protection Bureau (CFPB). It
helps explore complaint volumes, companies, financial products, reported
issues, geographical distribution, company response timeliness, and
complaint resolution outcomes.

The project uses data preparation, SQL-based analysis, DAX measures, and
interactive Power BI visualisations to turn complaint records into
insights that can support risk monitoring and operational
decision-making.

## Problem Statement

Consumers submit complaints to the CFPB about credit reports, debt
collection, cards, loans, and financial accounts. Risk and operations
teams need a clear view of where complaints are concentrated, what
issues drive them, which companies respond late, and how complaints are
closed.

Without this visibility, recurring problems may remain unresolved,
regulatory risk can increase, and customer trust may decline.

## Project Objectives

-   Measure the overall complaint volume and coverage.
-   Identify leading companies, products, sub-products, and issues.
-   Compare complaint volumes across US states.
-   Track company response timeliness and late-response risk.
-   Understand complaint resolution outcomes and identify areas for
    improvement.

## Dataset Overview

The project uses the **public CFPB Consumer Complaint Database**.

  -----------------------------------------------------------------------
  Attribute                           Project data
  ----------------------------------- -----------------------------------
  Total complaints                    20,676

  Companies                           302

  Products                            11

  Issues                              53

  Date range shown in project         18 June 2025 -- 1 May 2026

  Key fields                          Date, product, issue, company,
                                      state, ZIP code, tags, and response
  -----------------------------------------------------------------------

**Data coverage note:** The project presentation reports that 99.97% of
records fall between 29 April and 1 May 2026. This concentration should
be considered when interpreting date-based trends; it does not represent
an evenly distributed time series.

### Data source

-   [CFPB Consumer Complaint
    Database](https://www.consumerfinance.gov/data-research/consumer-complaints/)

## Tools and Technologies

  -----------------------------------------------------------------------
  Tool / Technology                   Purpose
  ----------------------------------- -----------------------------------
  **Power Query**                     Data cleaning, transformation, data
                                      type preparation, and handling
                                      missing values

  **SQL (MySQL-compatible)**          Querying and analysing complaint
                                      data to answer business questions

  **DAX**                             Creating measures for counts,
                                      percentages, and response
                                      timeliness

  **Microsoft Power BI**              Building the interactive,
                                      three-page dashboard

  **Microsoft Excel**                 Supporting data preparation where
                                      required
  -----------------------------------------------------------------------

## Project Workflow

1.  **Data preparation:** Load the complaint data and review its
    structure and fields.
2.  **Data cleaning:** Use Power Query to prepare data types,
    standardise text, and handle missing values.
3.  **Data analysis:** Use SQL queries to investigate complaint patterns
    and business questions.
4.  **Measure creation:** Develop DAX calculations for complaint counts,
    percentages, and timeliness.
5.  **Visualisation:** Build a three-page interactive Power BI
    dashboard.
6.  **Insight generation:** Interpret the results and identify possible
    operational actions.

## Data Cleaning and Transformation

The following transformations were carried out in Power Query:

-   Converted data types for dates, Complaint ID, and ZIP code.
-   Filled blank values with clear labels such as `Unknown` and
    `No Tag`.
-   Trimmed extra spaces and standardised company names to uppercase.
-   Removed the unused `Date sent to company` column.
-   Created additional **Year**, **Month**, and **Resolution** columns.
-   Created a Custom Column in Power Query to convert US state abbreviations into their full state names.
    Standardised state names to improve geographical identification and readability. Used the transformed state names for        state-level complaint analysis and geographical visualisations.

## Dashboard Pages

### 1. Complaint Overview

Provides a high-level view of complaint activity.

**KPI cards** - Total complaints - Total companies - Total products -
Total states

**Visuals and filters** - Top five companies by complaint volume -
Complaint date trend - Timely response donut chart - State slicer

<img width="602" height="343" alt="complaint overview" src="https://github.com/user-attachments/assets/0f2c2597-47cf-41a0-96ca-5caf75bc4cfe" />


### 2. Product Analysis

Explores the products and issues associated with consumer complaints.

**KPI cards** - Products - Sub-products - Issues - Sub-issues

**Visuals and filters** - Product bar chart and donut chart - Top
sub-products - Issue analysis - State slicer

<img width="604" height="340" alt="product analysis" src="https://github.com/user-attachments/assets/04fb2013-b2f7-4027-a306-ad0d366af73f" />


### 3. Geographical Analysis

Examines complaint distribution across locations and response
categories.

**KPI cards** - States - ZIP codes - Timely responses - Untimely
responses

**Visuals and filters** - State map - State complaint ranking - Detailed
table - Monthly complaint trend - Product slicer
<img width="605" height="338" alt="geographical analysis" src="https://github.com/user-attachments/assets/ec3a080d-d7b4-4284-9896-ae85fe5e2b09" />


## Key Insights

The following findings are reported in the project analysis:

  -----------------------------------------------------------------------
  Area                                Finding
  ----------------------------------- -----------------------------------
  Overall dataset                     20,676 complaints across 302
                                      companies

  Company analysis                    TransUnion recorded 7,178
                                      complaints, Equifax 6,016, and
                                      Experian 5,814

  Company concentration               The three credit bureaus accounted
                                      for 91.93% of all complaints

  Top issue                           Incorrect information, with 11,566
                                      complaints

  Credit reporting                    Credit reporting represented 94.50%
                                      in the project analysis

  Geographical analysis               Texas recorded 3,270 complaints and
                                      Florida recorded 3,054

  Response timeliness                 99.58% timely responses

  Late responses                      86 late responses

  Student loan segment                43.18% late-response rate

  Resolution                          74.62% closed with explanation;
                                      24.91% closed with non-monetary
                                      relief
  -----------------------------------------------------------------------

### Resolution breakdown

  Company response                    Complaints    Share
  --------------------------------- ------------ --------
  Closed with explanation                 15,429   74.62%
  Closed with non-monetary relief          5,151   24.91%
  Untimely response                           66    0.32%
  Closed with monetary relief                 30    0.15%

## Recommendations

Based on the project findings:

-   Track the three major credit bureaus separately because they account
    for most complaints.
-   Prioritise audits of account-accuracy and mixed-file errors, as
    incorrect information is the leading issue.
-   Escalate queues with repeated late responses, particularly in the
    student loan segment.
-   Compare state complaint counts per 100,000 residents before drawing
    conclusions about geographical risk.
-   Sample explanation-only complaint closures to review resolution
    quality.

## Conclusion

The dashboard highlights a strong concentration of complaints in credit
reporting and among three major credit bureaus. Although overall
response timeliness is high, some segments show a greater risk of late
responses. The dashboard brings together company, product, issue,
geographical, and resolution analysis to make these patterns easier to
explore.

## Future Enhancements

-   Include at least 12 months of data to support stronger trend and
    seasonality analysis.
-   Add a dedicated **Timely Response %** measure.
-   Create a late-responder analysis table.
-   Add company-level drill-through for more detailed investigation.
-   Move from a single flat table to a **star schema** with a dedicated
    date table.

## Repository Structure

A suggested GitHub repository structure is:

``` text
consumer-complaint-dashboard/
│
├── README.md
├── dashboard/
│   └── consumer_complaint_dashboard.pbix
├── screenshots/
│   ├── complaint-overview.png
│   ├── product-analysis.png
│   └── geographical-analysis.png
├── data/
│   └── README.md
└── sql/
    └── analysis_queries.sql
```

> Add the PBIX file, screenshots, SQL scripts, and dataset documentation
> to the repository if you intend to share them. The structure above is
> a suggested layout; it does not mean those files are already included.

## Author

**V Sakthipriya**\
Data Analytics Project --- Consumer Complaint Dashboard

------------------------------------------------------------------------

*This project was developed for learning and analytical purposes using
publicly available CFPB consumer complaint data.*
