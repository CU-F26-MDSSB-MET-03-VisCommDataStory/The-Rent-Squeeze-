# The Rent Squeeze: Who Bears the Housing-Cost Burden in Europe?

**Course:** Visual Communication and Data Storytelling  
**Project:** Group data story — R and Python analysis  
**Scope:** Europe, with Germany as a country case; main reference year 2025  
**Repository:** [The Rent Squeeze](https://github.com/CU-F26-MDSSB-MET-03-VisCommDataStory/The-Rent-Squeeze-)

## 1. Executive summary

Housing affordability is often discussed as a choice between renting and owning. However, that distinction does not tell the whole story. This project investigates how housing-cost pressure varies by housing tenure, income and country, and whether Germany follows the broader European pattern.

We combined complementary analyses in R and Python using official Eurostat data. Python establishes context by showing the size of housing tenure groups and their geographical distribution of overburden. R develops detailed comparisons of tenure, income, countries and historical trends. A separately labelled synthetic scenario illustrates how income and tenure could be examined together if joint observations were available.

The results challenge a simple assumption that owners with mortgages always face much less housing-cost pressure than market-price renters. In the 2025 data used for this project, the EU-27 overburden rates are 18.5% for market-price renters and 4.6% for owners with mortgages. In Germany, the corresponding rates are 13.2% and 13.0%. Germany also records higher overburden rates than the EU aggregate across all five income quintiles. Across Europe, renters' overburden rates differ substantially between countries.

Our central message is that housing-cost vulnerability depends on **where people live, how they occupy their homes and their economic circumstances**. The report distinguishes observed statistical findings from hypothetical model results and explains how both programming workflows can be reproduced.

*Documentation basis:* This report integrates the supplied group README, the documented R workflow and the Python contribution described by the team. The Python methods and results are reported as documented by the team; the Python scripts have not been independently executed for this report. Any later repository updates should be checked before final submission.

## 2. Background and motivation

Housing is an essential expense. When it absorbs a large share of disposable income, people may have less money available for food, transport, education, savings and other needs. Housing prices alone do not indicate whether people can afford their homes because the same cost can have very different consequences for people with different incomes.

The project initially concentrated on differences in housing-cost overburden between renters and homeowners. We refined the story after exploring the data: the German comparison did not fit the simple European pattern, and income emerged as an important complementary dimension. We added tenure population shares to explain how large the groups are, geographical maps to establish spatial context, historical comparisons to show change over time, and an exploratory synthetic model to address a limitation of the available data.

We chose Eurostat because it provides harmonised indicators that support cross-country comparison, with multiple years and clearly defined categories. We focused on a feasible core dataset early, then expanded only where additional data helped answer the story questions.

## 3. Research questions and story framing

1. **Which tenure groups face the highest housing-cost burden across Europe?**
2. **How does the housing-cost burden of market-price renters differ between European countries?**
3. **How does housing-cost overburden across tenure and income groups in Germany compare with the broader European pattern?**

Income inequality, historical trends and the synthetic scenario extend these questions rather than replacing them.

The initial hypothesis was that market-price renters generally experience more housing-cost pressure than homeowners and that lower-income people are particularly vulnerable. We treated this as an expectation to investigate, not as a predetermined conclusion. Germany provides the main contrast that directs the audience towards a more nuanced interpretation.

## 4. Target audience and personas

| Persona | Information needs | How the story responds |
|---|---|---|
| Elena — 28-year-old working professional in Germany considering homeownership | Understand differences between renting and owning with a mortgage | Germany's tenure chart; Germany–EU comparison; tenure population shares |
| Ogiyonke — 32-year-old South African IT professional considering European job offers | Understand housing-cost pressure among market-price renters in different countries | Ranked country comparison; geographical maps; historical renter trends |
| Sofia — 35-year-old housing policy researcher in Brussels | Investigate inequalities, trends and how housing systems differ | Population shares; income charts; Germany–EU comparisons; synthetic heatmap; time series |

These personas helped us select what comparisons mattered and how to communicate them. The story provides context for individual decisions and policy discussion. It does not predict an individual's expenses or prescribe specific housing or relocation decisions.

## 5. Data and core measure

### 5.1 Data sources

We use three Eurostat tables across the R and Python contributions.

| Source | Description | Main variables | Use |
|---|---|---|---|
| [ilc_lvho07c](https://ec.europa.eu/eurostat/databrowser/view/ilc_lvho07c/default/table?lang=en) | Housing-cost overburden rate by tenure status | Country, year, tenure, unit, value | R and Python: tenure rates, country comparisons, maps and trends |
| [ilc_lvho07b](https://ec.europa.eu/eurostat/databrowser/view/ilc_lvho07b/default/table?lang=en) | Housing-cost overburden rate by income quintile | Country, year, income quintile, unit, value | R: income inequality and Germany–EU comparisons; input to synthetic scenario |
| [ilc_lvho02](https://ec.europa.eu/eurostat/databrowser/view/ilc_lvho02/default/table?lang=en) | Population distribution by tenure status | Country, year, tenure, poverty-status filter, household-type filter, value | Python: size of the tenure groups |

Country outlines used in the Python maps are stored in [data/europe_countries.geojson](data/europe_countries.geojson), derived from Natural Earth (public domain). These geographical boundaries are a visualisation resource rather than a source of housing-cost statistics.

The main comparisons use 2025 observations. The R historical analysis covers 2015–2025. Country comparisons use available observations and the official EU-27 aggregate as a benchmark, not an unweighted arithmetic mean of country rates. A missing observation is not interpreted as zero.

### 5.2 What is housing-cost overburden?

The housing-cost overburden rate is the percentage of people living in households whose total housing costs exceed 40% of disposable household income, accounting for housing allowances.

For example, an overburden rate of 18.5% among market-price renters means that approximately 18.5 out of every 100 people living in that tenure group live in households above the 40% threshold. It does **not** mean that the average renter spends 18.5% of income on housing.

The denominator differs between tenure or income categories. The core measurement is a percentage of the relevant population, not an amount of rent in euros, a property price or the share of all households that rent.

A **percentage-point** difference is a subtraction between percentage rates. For example, 18.5% minus 4.6% equals 13.9 percentage points (pp).

### 5.3 Housing tenure

The project distinguishes four categories:

- **Market-price renters:** people living in rented accommodation at market prices.
- **Reduced-price or free renters:** people living in accommodation rented at reduced prices or provided free.
- **Owners with a mortgage or housing loan:** people living in owner-occupied homes with outstanding housing loans.
- **Owners without a mortgage or housing loan:** people living in owner-occupied homes without outstanding housing loans.

Population shares and overburden rates answer different questions: the first tells us how many people belong to a group, while the second tells us how common overburden is within that group.

### 5.4 Income quintiles

The income table separates the population into five equally sized groups by equivalised disposable income, which adjusts household income for household size and composition.

| Quintile | Interpretation |
|---|---|
| Q1 | Lowest-income 20% |
| Q2 | Next 20% (20th–40th percentile) |
| Q3 | Middle 20% (40th–60th percentile) |
| Q4 | Next 20% (60th–80th percentile) |
| Q5 | Highest-income 20% |

These are relative positions in the income distribution, not identical euro-income bands across countries.

### 5.5 Unit of observation

A selected observation in the overburden-by-tenure data represents one country or geographical aggregate, one year and one tenure group, with a corresponding overburden percentage. The income table instead identifies one income quintile per selected country and year. The original source tables can contain further dimensions; these must be filtered consistently before treating these keys as unique.

Neither selected observed overburden table provides the percentage for every combination of tenure and income. Joining country and year alone would not reveal that missing relationship.

## 6. Analytical workflow

The project is organised into two complementary workflows. R and Python do not need to be merged into one script: both can generate outputs for the same story using documented input files and consistent definitions.

### 6.1 R: data collection and preparation

The R contribution is implemented in [analysis/rent_squeeze_analysis.R](analysis/rent_squeeze_analysis.R).

1. Retrieve the two Eurostat overburden datasets through the official API. An initial attempt to use the R Eurostat package encountered a Windows application-control restriction on a dependency. The workflow was changed to use the JSON API directly with `jsonlite`.
2. Decode the JSON-stat response into structured data frames. This converts the multidimensional source response into a table suitable for filtering and plotting.
3. Save local CSV snapshots in the data directory. Later runs reuse the snapshots if available, so the plotted data do not silently change when Eurostat updates a release.
4. Select percentage units, relevant tenure and income groups, countries and years. Retain the EU-27 aggregate where it acts as a benchmark. Give coded categories readable labels.
5. Validate selected observations, including the uniqueness and expected size of comparison groups, before visualising them. For example, Germany and the EU across five quintiles should yield ten observations; two tenure groups across two locations should yield four.
6. Build descriptive comparisons and compute the synthetic scenario separately.
7. Generate and export all seven R graphs, together with the synthetic dataset, calibration results and session information.

We required data preparation even though Eurostat data were already organised. We did not need to clean raw household questionnaires or manually correct respondents. We did need to select the correct dimensions, ensure comparable units, label groups, check the selected data and avoid treating missing observations as real values.

The R packages used are `jsonlite` for JSON data retrieval and decoding, `dplyr` for data manipulation, and `ggplot2` for visualisation. Base R supports calculations and numerical calibration. The workflow was developed in Positron and executed in R 4.5.2.

### 6.2 Python: data collection and preparation

The documented Python contribution begins with [analysis/fetch_eurostat_data.py](analysis/fetch_eurostat_data.py).

1. Download the tenure-specific overburden table and the population tenure distribution table using the Python `eurostat` package.
2. Reshape the wide Eurostat tables into tidy long-format tables with the columns `geo`, `tenure`, `year` and `value`.
3. Filter the population distribution table to all household types (`hhcomp = TOTAL`) and total population across poverty-status groups (`rskpovth = TOTAL`). This avoids inadvertently reporting only a subgroup or keeping multiple rows for one country, tenure and year.
4. Check for duplicate country/tenure/year keys after filtering. The documented workflow expects zero duplicate rows.
5. Save CSV snapshots in the repository.
6. Use the saved data for the stacked tenure composition chart and the country maps. The maps also use the geographical outlines stored in the repository.

Python adds the size and spatial context of the tenure groups before the audience examines the rates. The documented tools include the Python Eurostat package, Matplotlib and GeoPandas. The repository's `requirements.txt` provides the dependency list.

The team also describes a separate Python historical line chart for mortgage owners in Germany, Italy, Spain and the EU-27, using an Excel export stored in the data directory.

### 6.3 Consistency and data versions

The supplied README documents revisions to the EU-27 and Denmark figures between the original 9 October 2026 export and the 12 November 2026 Python API download. The Python figures reported here refer to the 12 November snapshot.

For the final submission, keeping the data versions explicit matters as much as keeping the code. Where R and Python use the same comparisons, matching values should be checked against the saved snapshots. The principal Germany and EU market-renter and mortgage-holder figures documented in the README agree. This is not a comprehensive reconciliation of every country or year.

We recommend preserving the submitted CSVs, checking observation-status flags and coverage, and distinguishing exact reproduction from refreshing data for a new analysis.

## 7. Visualisations and findings

The following sequence integrates the two contributions rather than treating them as unrelated sets of graphs.

### 7.1 Context — who rents and who owns? (Python)

![Population distribution by tenure, 2025](visualisations/stacked_tenure_shares_2025.png)

**Chart design:** Stacked bar chart, with each country split into the four housing tenure groups. Countries are ordered by the share of tenants. The stacking makes the composition of the population visible.

**Dataset:** ilc_lvho02. **Script:** [stacked_tenure_shares.py](analysis/stacked_tenure_shares.py).

**Findings:** 52.8% of people in Germany live as tenants, compared with 31.5% in the EU-27. Mortgage owners represent 24.0% of Germany's population and 24.8% of the EU population. In Italy, 59.9% live in owner-occupied housing without a mortgage.

**Why it matters:** Germany's mortgage-owning population is substantial, so the housing-cost pressure it experiences is relevant to the overall story. The chart provides the context that a standalone overburden-rate comparison cannot provide. It does not explain why tenure structures differ.

### 7.2 The four tenure groups in Germany (R Visualisation 1)

![Housing-cost overburden by tenure in Germany](visualisations/visual1_germany_redesigned.png)

**Chart design:** Ordered bar chart comparing the four tenure groups. A common baseline and direct percentage labels make differences easy to understand.

**Dataset:** ilc_lvho07c. **Research question:** RQ1, Germany-specific component. **Persona:** Elena.

**Findings:** Market-price renters have an overburden rate of 13.2%, while owners with mortgages have a rate of 13.0%. Owners without mortgages experience lower overburden than those two groups.

**Why it matters:** Elena should not assume that moving from renting to owning with a mortgage automatically reduces her likelihood of being overburdened. These are population-level descriptive statistics, not the outcome of an individual financial decision.

### 7.3 Where are market-price renters most overburdened? (R Visualisation 2 and Python map)

![Ranked comparison of market-price renter overburden](visualisations/visual2_market_renters_redesigned.png)

![Map of market-price renter overburden](visualisations/map_overburden_RENT_MKT_2025.png)

**Chart design:** The horizontal ranking shows exact values and relative position; the choropleth map shows where higher and lower rates occur geographically. Both use the same definition of overburden, but answer different visual questions.

**Dataset:** ilc_lvho07c. **Research question:** RQ2. **Persona:** Ogiyonke.

Selected 2025 comparisons:

| Country or benchmark | Market-price renter overburden |
|---|---:|
| Romania | 56.0% |
| Netherlands | 39.5% |
| Spain | 26.8% |
| Italy | 22.3% |
| EU-27 | 18.5% |
| Germany | 13.2% |
| Finland | 12.3% |

The difference between Romania and Finland in these selected observations is 43.7 percentage points. Germany is 5.3 percentage points below the EU aggregate.

The map uses an equal-area projection (ETRS89-LAEA, EPSG:3035) to avoid misleading relative country areas. Higher rates are shown in darker colours, and missing observations in grey. Its colour scale is capped at a 40% overburden rate to retain differentiation elsewhere. Romania's true rate is 56%, not 40%; values above the cap cannot be distinguished by colour alone. This cartographic cap is separate from the 40%-of-income threshold used in the indicator definition.

**Why it matters:** Ogiyonke can see that national housing-affordability conditions vary substantially. Neither chart ranks the cheapest rents: salaries, local housing costs and regional conditions also matter.

### 7.4 Mortgage owners in Europe (Python)

![Map of housing-cost overburden among mortgage owners](visualisations/map_overburden_OWN_L_2025.png)

**Chart design:** Choropleth map of owners with a mortgage, using the same geographical approach as the renter map.

**Dataset:** ilc_lvho07c. **Research focus:** RQ1 and RQ3. **Personas:** Elena and Sofia.

**Findings:** Germany's mortgage-holder overburden rate is 13.0%, compared with 4.6% for the EU-27.

**Why it matters:** Viewing the two tenure maps together helps the audience understand that high housing-cost pressure does not affect the same tenure categories uniformly across countries. The map adds geographic context to the focused Germany–EU analysis.

### 7.5 Germany and EU tenure comparison (R Visualisation 4A)

![Germany versus the EU: market-price renters and mortgage owners](visualisations/visual4a_germany_eu_tenure.png)

**Chart design:** Faceted horizontal bars give Germany and the EU the same visual scale while keeping each comparison readable. This replaces an earlier dumbbell design in response to lecturer feedback.

| Tenure group | Germany | EU-27 |
|---|---:|---:|
| Market-price renters | 13.2% | 18.5% |
| Owners with mortgages | 13.0% | 4.6% |
| Renter minus mortgage-owner gap | 0.2 pp | 13.9 pp |

In Germany, the two rates are almost identical. Across the EU, renters are substantially more overburdened than owners with mortgages. Germany's mortgage-holder rate exceeds the EU aggregate by 8.4 percentage points, whereas its market-price renter rate is lower by 5.3 percentage points.

**Dataset:** ilc_lvho07c. **Research question:** RQ3. **Personas:** Elena and Sofia.

**Why it matters:** Germany challenges a blanket conclusion about renting versus ownership. The small 0.2 pp difference is descriptive; we do not claim statistical equivalence or significance without uncertainty estimates. The data do not establish why Germany differs. The pattern motivates looking at income and other possible dimensions of affordability.

### 7.6 Income inequality across the EU (R Visualisation 3)

![Housing-cost overburden by income quintile in the EU](visualisations/visual3_income_groups_redesigned.png)

**Chart design:** Bars compare income quintiles in their natural order, with direct labels so the size of inequality can be read.

| Income quintile | EU-27 overburden |
|---|---:|
| Q1 — lowest 20% | 25.8% |
| Q2 | 6.9% |
| Q3 | 3.1% |
| Q4 | 1.5% |
| Q5 — highest 20% | 0.5% |

The lowest-income group's overburden rate is 25.3 percentage points higher than that of the highest-income group. The steep decline from Q1 to Q2 illustrates how concentrated overburden is among the lowest-income people.

**Dataset:** ilc_lvho07b. **Persona:** Sofia.

**Why it matters:** Housing affordability is an issue of resources as well as housing tenure. This chart demonstrates that severe housing-cost pressure is very unevenly distributed across income groups.

### 7.7 Germany compared with the EU across income groups (R Visualisation 4B)

![Comparative income profiles for Germany and the EU](visualisations/visual4b_germany_eu_income.png)

**Chart design:** Comparative income profiles place the same five ordered quintiles along the horizontal axis, with separate lines for Germany and the EU. The lines connect ordered groups, not successive years.

| Income quintile | Germany | EU-27 | Germany minus EU |
|---|---:|---:|---:|
| Q1 — lowest 20% | 31.5% | 25.8% | 5.7 pp |
| Q2 | 12.1% | 6.9% | 5.2 pp |
| Q3 | 7.0% | 3.1% | 3.9 pp |
| Q4 | 3.8% | 1.5% | 2.3 pp |
| Q5 — highest 20% | 1.5% | 0.5% | 1.0 pp |

Both profiles show decreasing overburden as income rank increases. Germany's rates are above the EU aggregate for every quintile in the selected data. The absolute gap is largest for the lowest-income group and narrows towards the highest-income group.

**Dataset:** ilc_lvho07b. **Research question:** RQ3. **Persona:** Sofia.

**Why it matters:** Germany's relatively low market-price renter rate compared with the EU must not be interpreted as proof that all Germans experience lower housing-cost pressure. The income profile adds an important different perspective.

Visualisations 4A and 4B complement each other: 4A asks how the burden differs by tenure; 4B asks how it differs by income rank. They do not prove that Germany's unusual tenure pattern is caused by income because neither source gives the joint distribution of income and tenure.

### 7.8 Historical changes in housing-cost pressure (R and Python)

![Market-price renter overburden, 2015–2025](visualisations/optional_housing_cost_trends.png)

The R time series tracks market-price renter overburden in Germany and the EU-27 from 2015 to 2025. A line chart is appropriate because time has a natural order and the direction of change is central to the question.

The documented pattern is an overall decline for both Germany and the EU-27, with a particularly sharp German decline between 2019 and 2020. In 2025 the rates are 13.2% and 18.5%, respectively.

The Python contribution also includes [rent_squeeze_line_chart.py](analysis/rent_squeeze_line_chart.py), which the README describes as a historical comparison of mortgage owners in Germany, Italy, Spain and the EU-27 from an Excel export in the data directory. This is a complementary perspective because it examines mortgage holders rather than market-price renters.

**Why it matters:** A snapshot tells us where groups stand at one point in time, not how their situation has developed. Historical comparisons can reveal emerging patterns and questions for further investigation. The R chart cannot establish the causes of the sharp decline. Changes in survey methodology or comparability should also be checked. The exact Python line-chart period, output filename and numerical findings were not specified in the supplied documentation and are not asserted here.

## 8. Synthetic scenario — examining income and tenure together (R Visualisation 5)

![Hypothetical income-by-tenure scenario for Germany](visualisations/visual5_synthetic_income_tenure.png)

### 8.1 Why a simulation was necessary

After the observed comparisons we wanted to ask a more precise question: for example, what percentage of people who are simultaneously low-income and market-price renters in Germany experience overburden?

The tenure table tells us the overburden rate among market-price renters overall. The income table tells us the overburden rate among the lowest-income group overall. Neither tells us the percentage for the intersection of those two groups.

The two marginal distributions do not identify the joint distribution. Joining the tables on country and year would produce combinations of categories, but would not produce observed joint rates. We therefore followed the lecturer's suggestion to develop an explicitly hypothetical scenario rather than implying that missing observations had been measured.

### 8.2 How the scenario was constructed

The model uses the observed German tenure-specific rates as calibration targets and the observed income profile to inform the relative odds of overburden. A simplifying assumption distributes income quintiles equally within each tenure group: each of the five quintiles receives a weight of 20% within that tenure.

The method constructs a common relative income pattern on the log-odds scale and adjusts a tenure-specific level so that the mean of the five hypothetical rates reproduces the observed tenure rate. The logistic transformation keeps simulated probabilities between zero and one. Conceptually, a probability for tenure group t and income quintile q is expressed as:

`p(t,q) = logistic(a(t) + b(q))`

Here `b(q)` represents the income profile and `a(t)` is adjusted separately for each tenure group. Under the equal-weight assumption, the five probabilities average to the corresponding observed tenure target.

There are four tenure groups and five income quintiles, producing 20 modelled combinations. These are synthetic group-level rates, not simulated records for actual individual households.

### 8.3 Calibration and validation

The calibration checks compare each tenure group's simulated average against its observed target under the assumed equal weights. They passed when the R script was executed.

The results are stored in:

- [Synthetic income–tenure scenario](data/rent_squeeze_synthetic_income_tenure.csv)
- [Synthetic calibration validation](data/rent_squeeze_synthetic_validation.csv)

Calibration checks internal mathematical consistency. It does not prove that the 20 cell estimates are correct in the real world. The model calibrates the tenure-specific rates, not both sets of population margins simultaneously. The income pattern guides relative odds; the assumed pattern should not be mistaken for an independently discovered result.

### 8.4 What the heatmap communicates

The five income groups form the columns and the four tenure groups form the rows. Each labelled tile displays a simulated overburden rate, and darker colour indicates higher simulated pressure. This makes the hypothetical joint pattern easy to inspect.

Under the stated assumptions, low-income market-price renters and low-income mortgage owners have the largest simulated housing-cost burdens. The heatmap illustrates how vulnerability could be concentrated at the intersection of tenure and income. Its pattern is influenced by the observed margins and the model assumptions.

### 8.5 What the heatmap cannot establish

- The values are not observed Eurostat statistics or validated population estimates.
- Real income distributions within tenure groups may not be equal.
- The model does not establish that income explains Germany's tenure gap.
- Different modelling assumptions could produce different joint patterns.
- There is no basis for drawing causal conclusions or predicting individual outcomes.

The synthetic output is separated from the observed data in both filenames and the visual annotation. An empirical joint table or appropriately weighted household-level survey data would be needed to test the simulated patterns.

## 9. Visual communication and response to feedback

The story uses chart types chosen for the audience's task rather than for visual complexity.

| Communication need | Design decision | Reason |
|---|---|---|
| Show who belongs to each tenure category | Stacked bars | Put rates into population context |
| Compare exact rates | Ordered or horizontal bars with labels | Common baseline makes magnitudes comparable |
| Examine geography | Choropleth maps | Show spatial differences |
| Compare two locations | Faceted bars and income profiles | Maintain comparable scales and focus on Germany versus the EU |
| Examine change | Time-series lines | Preserve chronological order |
| Explore two categorical dimensions | Labelled heatmap | Show 20 hypothetical combinations compactly |

The R visuals were revised following the lecturer's feedback: use one clear title rather than a title and redundant subtitle, replace dumbbell charts with more appropriate comparisons, improve labels and spacing, and distinguish synthetic data transparently. The Python context charts respond to the need to establish tenure population sizes before interpreting overburden.

Throughout the project, the aim was to minimise unnecessary decoration, maintain meaningful colours, use readable labels, direct attention to the data story and acknowledge the source. These choices support interpretation rather than just making the graphs attractive.

## 10. Overall answers to the research questions

**RQ1 — Which tenure groups face the highest burden?** Market-price renters face a substantially higher overburden rate than mortgage owners at EU-27 level (18.5% versus 4.6%). Germany is an important exception to that contrast, with the two rates nearly equal. The size of each group also matters when considering the scope of housing-cost pressure.

**RQ2 — How does renter overburden differ between countries?** There is considerable variation: Romania records 56.0%, whereas Finland records 12.3% in the selected comparisons. Germany records 13.2%, below the EU aggregate. Country-level housing-cost pressure should not be confused with absolute rents or individual affordability.

**RQ3 — How does Germany compare with Europe?** Germany exhibits a much smaller renter–mortgage-owner gap than the EU-27, and its overburden rates are higher across every income quintile in the selected data. The historical analysis and Python context charts further qualify this comparison.

These findings are descriptive. Neither the observed income/tenure tables nor the synthetic scenario establishes the cause of the above patterns.

## 11. Reproducibility

### 11.1 Repository and data structure

The group repository separates analysis scripts, data snapshots and exported graphics. This avoids dependence on local absolute paths or unsaved workspace objects.

| Component | Files documented in the README |
|---|---|
| R analysis | `analysis/rent_squeeze_analysis.R` |
| Python fetch and charts | `analysis/fetch_eurostat_data.py`, `analysis/stacked_tenure_shares.py`, `analysis/map_overburden.py`, `analysis/rent_squeeze_line_chart.py` |
| R observed snapshots | `data/rent_squeeze_ilc_lvho07c.csv`, `data/rent_squeeze_ilc_lvho07b.csv` |
| Python observed snapshots | `data/eurostat_overburden_by_tenure.csv`, `data/eurostat_tenure_shares.csv` |
| Python spatial and historical inputs | `data/europe_countries.geojson`, Excel export in `data/` |
| R synthetic checks | `data/rent_squeeze_synthetic_income_tenure.csv`, `data/rent_squeeze_synthetic_validation.csv` |
| Environment information | `requirements.txt`, `data/rent_squeeze_session_info.txt` |
| Graphics | `visualisations/` |

This inventory describes documented project contributions; the latest repository state should be checked when marking or after team changes.

### 11.2 Step 1 — Clone the repository

In a terminal (PowerShell on Windows):

```bash
git clone https://github.com/CU-F26-MDSSB-MET-03-VisCommDataStory/The-Rent-Squeeze-.git
cd The-Rent-Squeeze-
```

Open this folder in Positron or another suitable editor. Keep the repository root as the working directory for both languages.

### 11.3 Step 2 — Reproduce the R contribution

In the **R console**, install the required packages if necessary:

```r
install.packages(c("jsonlite", "dplyr", "ggplot2"))
```

Run the complete script:

```r
source("analysis/rent_squeeze_analysis.R")
```

The script loads local snapshots when available or downloads the data if needed. It prepares the observations, generates plots, performs calibration checks and saves the results.

Expected message from the tested script:

```text
Seven graphs exported. Synthetic calibration checks passed.
```

The R workflow was tested by restarting the R session and executing the complete script, including after moving it to the analysis folder. It ran under R 4.5.2. The package build-version warnings displayed during the test did not prevent successful execution. See [R session information](data/rent_squeeze_session_info.txt) for recorded environment details.

The successful test demonstrates independence from earlier workspace objects on the tested machine. It is not a claim that the workflow was independently tested on every operating system or another computer.

### 11.4 Step 3 — Reproduce the Python contribution

Run the following in a **terminal**, from the repository root. The activation command shown is for Windows PowerShell.

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python -m pip install geopandas
```

On macOS or Linux, activation is normally `source .venv/bin/activate`.

For reproduction of the submitted figures, retain the saved snapshots if they are available. The documented fetch command can be used if the data are missing, or if intentionally refreshing the analysis:

```powershell
python analysis/fetch_eurostat_data.py
```

The fetch script is documented as checking duplicates after the required filters. The expected duplicate count is zero. Investigate any non-zero count before drawing the charts. A fresh API fetch can return revised values and may replace saved snapshots, so it is not necessarily identical to reproducing the submitted version.

Run the chart commands documented by the Python contributor:

```powershell
python analysis/stacked_tenure_shares.py 2025
python analysis/map_overburden.py RENT_MKT 2025
python analysis/map_overburden.py OWN_L 2025
```

The images are exported to `visualisations/`. The README lists further map options: `OWN_NL`, `RENT_FR` and `TOTAL`.

The separate `analysis/rent_squeeze_line_chart.py` is documented as using an Excel export in `data/`. Confirm its exact input filename, arguments, dependencies and generated output against the script before running it; these details were not provided in the supplied README.

The Python reproduction instructions describe the team's documented method. They have not been independently tested for this report.

### 11.5 Step 4 — Check outputs and version control

- Check that the expected charts appear in the visualisations folder.
- Compare the plotted values to the saved CSV observations.
- Check calibration results for the synthetic scenario.
- Preserve the exact data snapshots and environment information used for the submission.
- Verify that the README describes each active script and that figures referenced in this report still exist.
- Use Git to share updated scripts and outputs, avoiding unnecessary generated previews, virtual environments or unrelated changes.

The R and Python contributions remain separate in the codebase; this is intentional. Reproducibility depends on documenting the start-to-finish process for both, not on using one programming language.

## 12. Limitations and future work

1. **Indicator scope:** Overburden measures severe housing-cost pressure relative to income, not absolute rents, quality of housing or purchase prices.
2. **Geographical aggregation:** Country data can conceal substantial differences between cities and rural regions.
3. **Coverage and data quality:** Availability differs between countries and years; reliability flags, missing values and possible breaks in series should be reviewed before final comparisons.
4. **Revisions:** Eurostat may revise published observations. Different download dates can produce different rates.
5. **No observed joint income–tenure distribution:** The selected tables cannot establish how the overburden rate varies simultaneously by both dimensions.
6. **Synthetic assumptions:** Equal weights and a shared relative income profile may not represent the real tenure-specific income distribution. Calibration is not empirical validation.
7. **No causal identification:** The analyses do not demonstrate the effects of housing policy, interest rates, demographics or income on differences between countries.
8. **Personal decisions:** National rates alone cannot predict individuals' affordability.
9. **Historical comparability:** Sharp movements require further investigation of data flags, methodology and possible economic explanations.
10. **Documentation and testing:** The group README is the basis for the Python section; a final repository-level check, including the mortgage-owner line chart, should confirm its exact reproducibility and findings.

Future analysis could use appropriately authorised EU-SILC household microdata or an observed cross-tabulation by income and tenure, regional housing indicators, housing-policy variables, uncertainty estimates and consistent historical releases. This would allow more specific questions about vulnerability without treating synthetic scenarios as evidence about actual households.

## 13. Conclusion

Housing affordability is not a simple choice between renting and owning. Our project demonstrates how housing-cost overburden varies by country, tenure and income.

The European comparison shows that market-price renters experience substantial pressure relative to mortgage owners. Germany challenges that general pattern: market-price renters and mortgage owners experience almost identical overburden rates, and mortgage owners account for about a quarter of its population. The income results reveal that lower-income people face much higher pressure and that Germany's overburden rates exceed the EU-27 benchmark across all five income quintiles.

The geographical maps, historical charts and ranked comparisons provide different ways to understand these patterns. The synthetic heatmap makes the missing joint income-tenure perspective visible without pretending that those hypothetical values were observed.

By combining R and Python, the project connects population context, geographical variation, detailed group comparisons, historical developments and exploratory modelling in one coherent data story. Its main contribution is not to establish that one tenure type is always better than another, but to show why housing affordability has to be understood in context.

## 14. Sources and documentation

- Eurostat, European Commission: [Housing-cost overburden rate by tenure status — ilc_lvho07c](https://ec.europa.eu/eurostat/databrowser/view/ilc_lvho07c/default/table?lang=en).
- Eurostat, European Commission: [Housing-cost overburden rate by income quintile — ilc_lvho07b](https://ec.europa.eu/eurostat/databrowser/view/ilc_lvho07b/default/table?lang=en).
- Eurostat, European Commission: [Population distribution by tenure status — ilc_lvho02](https://ec.europa.eu/eurostat/databrowser/view/ilc_lvho02/default/table?lang=en).
- Natural Earth: [Geographical boundary data](https://www.naturalearthdata.com/).
- [Group project README](README.md) — documented analysis, team findings, methods and reproduction instructions.
- [Project repository](https://github.com/CU-F26-MDSSB-MET-03-VisCommDataStory/The-Rent-Squeeze-).

The synthetic scenario is a project-generated illustrative model, derived from observed margins but not published as joint Eurostat statistics.
