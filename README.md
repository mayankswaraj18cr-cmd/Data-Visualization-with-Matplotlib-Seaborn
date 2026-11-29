# Data Visualization with Matplotlib & Seaborn

![Python](https://img.shields.io/badge/python-3.10%2B-blue) ![matplotlib](https://img.shields.io/badge/matplotlib-charts-orange) ![seaborn](https://img.shields.io/badge/seaborn-0.12%2B-lightblue) ![Offline](https://img.shields.io/badge/web%20app-offline-success) ![License: MIT](https://img.shields.io/badge/license-MIT-green)

Clear, honest charts built from the seaborn **tips** dataset (244 restaurant meals), an **interactive offline web version** of the same charts, and a **research paper** with the full source code. Built for the InternCircle Data Science & AI internship, Project 02, by **Mayank Swaraj**.

![Dashboard](charts/dashboard.png)

---

## Table of contents
1. [Overview](#1-overview)
2. [Highlights](#2-highlights)
3. [Results at a glance](#3-results-at-a-glance)
4. [Data profile](#4-data-profile)
5. [Quick start](#5-quick-start)
6. [Project structure](#6-project-structure)
7. [Questions and charts](#7-questions-and-charts)
8. [Chart-by-chart guide](#8-chart-by-chart-guide)
9. [Code walkthrough](#9-code-walkthrough)
10. [Web app guide](#10-web-app-guide)
11. [Design principles and decisions](#11-design-principles-and-decisions)
12. [Data dictionary](#12-data-dictionary)
13. [Customising](#13-customising)
14. [Reproducibility](#14-reproducibility)
15. [Verification](#15-verification)
16. [Limitations](#16-limitations)
17. [Honesty review checklist](#17-honesty-review-checklist)
18. [Troubleshooting](#18-troubleshooting)
19. [FAQ](#19-faq)
20. [Glossary](#20-glossary)
21. [Requirement checklist](#21-requirement-checklist)
22. [Roadmap](#22-roadmap)
23. [Contributing and CI](#23-contributing-and-ci)
24. [Publishing this repository](#24-publishing-this-repository)
25. [References](#25-references)
26. [Author](#26-author)
27. [License](#27-license)

---

## 1. Overview
A chart is only useful when a reader can see the finding without help. This project builds a small set of charts that follow that rule:

- every chart answers **one written question**;
- every title **states its finding** instead of naming variables;
- colours are **colour-blind safe**;
- axes are **honest** (bars start at zero, nothing is cut off, units are shown).

The same charts are delivered three ways: as Python code (`viz.py`) that saves images, as a single offline HTML app with filters, and as a research paper that explains the choices and includes all the code.

**Scope.** The analysis is descriptive. The dataset is small (244 meals from one waiter), so the project is about *how to show data honestly*, not about proving facts on tipping.

## 2. Highlights
- **Five charts:** histogram, box plot, scatter plot with trend line, bar chart, and an annotated correlation heatmap.
- **2 by 2 dashboard** saved at 150 dpi, plus each chart saved separately.
- **Generated titles:** every finding in a title is computed from the data, so text and chart cannot disagree.
- **Colour-blind-safe palette:** orange and blue from the Okabe-Ito set; red and green are never used together.
- **Interactive web app:** one 18 KB HTML file with the data embedded; no server, internet or libraries. Filters for day, time and smoker status; a **Save dashboard PNG** button.
- **Small-sample guard:** the app refuses to chart fewer than 5 meals.
- **Research paper:** 5 pages with tables, the dashboard figure, an honesty checklist, limitations, references and full code listings.
- **Offline fallback:** `viz.py` uses a bundled `tips.csv` if the seaborn download fails.

## 3. Results at a glance
Dataset: 244 meals recorded by one waiter.

| Chart | Finding (generated from the data) |
|---|---|
| Histogram | 77% of meals cost under $25 (median $17.80) |
| Box plot | Median tips are highest on Sun ($3.15) and lowest on Thur ($2.30) |
| Scatter plot | Each extra $10 on the bill adds about $1.05 in tip (r = 0.68) |
| Bar chart | Tips average 16.1% of the bill; Fri is highest (17.0%) |
| Heatmap | Strongest link: total_bill and tip (r = 0.68) |

The fitted trend line is `tip = 0.92 + 0.105 × total_bill`.

**Tips by day**

| Day | Meals | Median bill | Median tip | Mean tip (% of bill) |
|---|---|---|---|---|
| Thur | 62 | $16.20 | $2.30 | 16.1% |
| Fri | 19 | $15.38 | $3.00 | 17.0% |
| Sat | 87 | $18.24 | $2.75 | 15.3% |
| Sun | 76 | $19.63 | $3.15 | 16.7% |

**Correlation matrix**

| | total_bill | tip | size |
|---|---|---|---|
| total_bill | 1.00 | 0.68 | 0.60 |
| tip | 0.68 | 1.00 | 0.49 |
| size | 0.60 | 0.49 | 1.00 |

> **Read the day results with care.** Friday has only 19 meals, and day is mixed up with meal time (see [Data profile](#4-data-profile)), so the "highest day" findings are descriptions of this sample, not rules.

## 4. Data profile
**Summary statistics (244 meals, no missing values)**

| | total_bill | tip | size | tip as % of bill |
|---|---|---|---|---|
| mean | 19.79 | 3.00 | 2.57 | 16.08 |
| std | 8.90 | 1.38 | 0.95 | 6.11 |
| min | 3.07 | 1.00 | 1 | 3.56 |
| 25% | 13.35 | 2.00 | 2 | 12.91 |
| median | 17.80 | 2.90 | 2 | 15.48 |
| 75% | 24.13 | 3.56 | 3 | 19.15 |
| max | 50.81 | 10.00 | 6 | 71.03 |

The maximum tip share (71%) comes from a very small bill and is the extreme upper end of the tip-percentage distribution.

**Meals by day and time**

| Day | Dinner | Lunch |
|---|---|---|
| Thur | 1 | 61 |
| Fri | 12 | 7 |
| Sat | 87 | 0 |
| Sun | 76 | 0 |

**Important consequence:** Thursday is almost entirely lunch, while Saturday and Sunday are entirely dinner. Differences "between days" are therefore also differences between lunch and dinner, and between bill sizes. The data cannot separate these effects.

**By time of day**

| Time | Meals | Median bill | Median tip | Mean tip (% of bill) |
|---|---|---|---|---|
| Dinner | 176 | $18.39 | $3.00 | 15.95% |
| Lunch | 68 | $15.96 | $2.25 | 16.41% |

Lunch tips are smaller in dollars but slightly larger as a share of the bill.

**By smoker status**

| Smoker | Meals | Median tip | Mean tip (% of bill) |
|---|---|---|---|
| No | 151 | $2.74 | 15.93% |
| Yes | 93 | $3.00 | 16.32% |

**By party size**

| Size | Meals | Median tip | Mean tip (% of bill) |
|---|---|---|---|
| 1 | 4 | $1.42 | 21.73% |
| 2 | 156 | $2.50 | 16.57% |
| 3 | 38 | $3.29 | 15.22% |
| 4 | 37 | $3.76 | 14.59% |
| 5 | 5 | $5.00 | 14.15% |
| 6 | 4 | $5.00 | 15.62% |

Sizes 1, 5 and 6 have only 4 to 5 meals each, so their averages are unreliable. Tip *share* falls as party size grows, even though the dollar tip rises.

**Box-plot outliers (1.5 × IQR rule):** Saturday 6, Thursday 2, Friday 0, Sunday 0.

## 5. Quick start
Requirements: Python 3.10 or newer. The project was run with Python 3.12 and seaborn 0.13.2.

```bash
git clone <your-repo-url>
cd <your-repo-folder>

python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -r requirements.txt

python viz.py          # writes charts/*.png (5 charts + dashboard) and takeaways.md
python build_html.py   # writes tips_visualization_lab.html (single offline file)
python build_paper.py  # writes P02_Research_Paper_and_Source.pdf
```

Open `tips_visualization_lab.html` by double-clicking it, or run `open tips_visualization_lab.html` (macOS), `xdg-open tips_visualization_lab.html` (Linux) or `start tips_visualization_lab.html` (Windows).

**What each command produces**

| Command | Output |
|---|---|
| `python viz.py` | `charts/hist.png`, `box.png`, `scatter.png`, `bar.png`, `heat.png`, `dashboard.png`; `takeaways.md`; the findings printed to the terminal |
| `python build_html.py` | `tips_visualization_lab.html` (prints "244 rows embedded") |
| `python build_paper.py` | `P02_Research_Paper_and_Source.pdf` (5 pages) |

**Google Colab:** upload `viz.py` and `tips.csv`, then run:
```python
!pip install seaborn
!python viz.py
```

## 6. Project structure
```
.
├── viz.py                          chart code: load data, build takeaways, save charts and dashboard
├── build_html.py                   embeds tips.csv into the web app template
├── app_template.html               web app template (data injected at build time)
├── tips_visualization_lab.html     generated, self-contained interactive app
├── build_paper.py                  builds the research paper from the live data
├── paperkit.py                     PDF styling helper used by build_paper.py
├── tips.csv                        the tips dataset (offline fallback)
├── takeaways.md                    one finding per chart
├── requirements.txt
├── charts/
│   ├── hist.png  box.png  scatter.png  bar.png  heat.png
│   ├── dashboard.png               2x2 dashboard (histogram, box, scatter, heatmap)
│   ├── app_render_all.png          screenshot of the web app
│   └── app_render_sat_dinner.png   screenshot with Day = Sat, Time = Dinner
├── P02_Research_Paper_and_Source.pdf
└── README.md
```

## 7. Questions and charts
Four questions were written before any chart was drawn, plus a fifth to compare tip share across days. Each was matched to the chart type that suits it.

| # | Question | Chart | Why this chart |
|---|---|---|---|
| 1 | How are bills distributed? | Histogram | One number: show its shape |
| 2 | Do tips differ by day? | Box plot | Compare a number across groups |
| 3 | Does a bigger bill mean a bigger tip? | Scatter plot with trend line | Two numbers: show the relationship |
| 4 | Do diners tip a similar share each day? | Bar chart (zero baseline) | Compare group averages honestly |
| 5 | Which numbers move together? | Annotated correlation heatmap | Summarise pairwise correlation |

## 8. Chart-by-chart guide

### 8.1 Histogram: how are bills distributed?
- **Code:** `sns.histplot(df.total_bill, bins=20, ...)` in Python; $5 bins in the web app.
- **How to read:** each bar counts meals in a bill range. The tall bars sit between roughly $10 and $20.
- **Finding:** 77% of meals cost under $25 (median $17.80). The tail to the right is long: a few meals cost $40 to $50.
- **Choices:** one colour, count on the y-axis starting at zero, axis labels with units.

### 8.2 Box plot: do tips differ by day?
- **Code:** `sns.boxplot(data=df, x="day", y="tip", order=DAYS, ...)` with days in calendar order (Thur, Fri, Sat, Sun).
- **How to read:** the box is the middle 50% of tips, the line inside is the median, whiskers reach 1.5 × IQR, dots are unusual tips.
- **Finding:** median tips are highest on Sunday ($3.15) and lowest on Thursday ($2.30). Saturday has the most unusual high tips (6 dots).
- **Caution:** days differ in meal time and bill size (see [Data profile](#4-data-profile)).

### 8.3 Scatter plot: does a bigger bill mean a bigger tip?
- **Code:** `sns.scatterplot(..., hue="time", palette=PAL)` plus `sns.regplot(..., scatter=False)` for the dashed trend line.
- **How to read:** each dot is one meal, orange for lunch and blue for dinner; the dashed line is the least-squares fit.
- **Finding:** each extra $10 on the bill adds about $1.05 in tip (r = 0.68). The relationship is clearly positive but loose: many meals with the same bill leave very different tips.
- **Choices:** colour carries meaning (meal time); transparency in the web app reveals overlapping dots.

### 8.4 Bar chart: do diners tip a similar share each day?
- **Code:** `sns.barplot(data=df, x="day", y="tip_pct", errorbar=None, ...)` with `ylim=(0, None)`.
- **How to read:** bar height is the average tip as a percentage of the bill. Bars start at zero, so heights compare honestly.
- **Finding:** tips average 16.1% of the bill, and the four days differ by under two percentage points (15.3% to 17.0%). Friday is highest but has only 19 meals.
- **Choices:** value labels on the bars in the web app; no error bars (see Limitations).

### 8.5 Correlation heatmap: which numbers move together?
- **Code:** `sns.heatmap(df[["total_bill","tip","size"]].corr(), annot=True, fmt=".2f", cmap="Blues", vmin=0, vmax=1)`.
- **How to read:** closer to 1 means the two numbers rise together; the diagonal is always 1.
- **Finding:** the strongest link is total_bill and tip (r = 0.68); party size is moderately related to both the bill (0.60) and the tip (0.49).
- **Choices:** single-hue scale, fixed 0 to 1 range, every cell annotated.

## 9. Code walkthrough

### 9.1 `viz.py`
| Function | Purpose |
|---|---|
| `load()` | Loads the tips data (seaborn, with `tips.csv` fallback) and adds the `tip_pct` column |
| `takeaways(df)` | Computes one finding sentence per chart from the data |
| `charts(df, t)` | Draws and saves the five single charts, the 2 by 2 dashboard, and `takeaways.md` |

**Palette.** Orange and blue from the Okabe-Ito set, chosen to stay distinguishable under common colour-vision deficiencies:
```python
PAL = {"Lunch": "#E69F00", "Dinner": "#0072B2"}
```

**Findings are computed, not typed.** For example:
```python
slope = np.polyfit(df.total_bill, df.tip, 1)[0]
scatter = f"Each extra $10 on the bill adds about ${slope * 10:.2f} in tip (r = {c.loc['total_bill', 'tip']:.2f})"
```

**A matplotlib gotcha.** Matplotlib treats text between two `$` signs as mathematics, which would drop spaces and shrink the text. Titles therefore escape the dollar sign:
```python
ax.set_title(t[k].replace("$", r"\$"), fontsize=10, loc="left", wrap=True)
```
The unescaped sentences are still saved in `takeaways.md`.

**Non-interactive backend.** `matplotlib.use("Agg")` lets the script run on servers and CI without opening windows.

### 9.2 `build_html.py`
Reads `tips.csv`, converts each meal to a compact row `[total_bill, tip, smoker, day, time, size]`, and replaces the `__DATA__` placeholder in `app_template.html`. The result is one self-contained file.

### 9.3 `app_template.html`
Plain HTML, CSS and JavaScript. Main pieces:

| Piece | Role |
|---|---|
| `cv()`, `axes()` | Canvas helpers: high-DPI scaling, gridlines, tick labels, axis titles |
| `hist`, `box`, `sc`, `bar`, `heat` | One drawing function per chart; each also writes its finding into the card title |
| `render()` | Applies the filters, then redraws all charts (or shows the small-sample message) |
| `mean`, `q`, `corr` | Mean, quantile (linear interpolation, like pandas) and Pearson correlation |
| Save button | Composites the five canvases and titles into one PNG download |

### 9.4 `build_paper.py` and `paperkit.py`
`build_paper.py` loads the data through `viz.py`, computes every table and sentence from it, and passes them to `paperkit.py`, which lays out the PDF (cover summary box, sections, tables, figure, references, closing quote, and the source-code appendix).

## 10. Web app guide
`tips_visualization_lab.html` is a single file of about 18 KB. The 244 rows are embedded, and charts are drawn on canvas, so it works offline.

![Web app](charts/app_render_all.png)

**Controls**

| Control | What it does |
|---|---|
| Day, Time, Smoker | Filter the meals; every chart and title updates immediately |
| Meal counter | Shows how many meals match the filters |
| Save dashboard PNG | Downloads all five charts and their titles as one image (`tips_dashboard.png`) |

**How each chart is computed in the app**

| Chart | Method |
|---|---|
| Histogram | $5 bill ranges (0 to 55); title reports the share under $25 and the median bill |
| Box plot | Quartiles per day by linear interpolation; whiskers at 1.5 × IQR; dots beyond the whiskers; title names the day with the highest median |
| Scatter plot | One dot per meal; least-squares line `tip = a + b × bill`; title reports `10 × b` and Pearson r |
| Bar chart | Mean of `tip / bill × 100` per day, axis 0 to 25, with value labels |
| Heatmap | Pearson correlations of bill, tip and size; blue scale from 0 to 1; strongest off-diagonal pair named in the title |

**Example: filtering to Saturday dinners**

![Saturday dinner](charts/app_render_sat_dinner.png)

With Day = Sat and Time = Dinner, the app shows 87 meals and the finding "Each extra $10 on the bill adds about $1.21 in tip (r = 0.70)": a slightly steeper relationship than for all meals.

**Small samples:** with fewer than 5 matching meals the app replaces every title with "Not enough meals to chart (need 5 or more)" and leaves the charts empty. For example, Fri + Lunch + Smoker gives only 6 meals, so its statistics should be read as very rough.

**Privacy and portability:** the page makes no network requests and stores nothing. It uses only standard browser features (canvas, CSS grid, template strings), so any current desktop or mobile browser works.

## 11. Design principles and decisions
| Decision | Reason |
|---|---|
| Titles state the finding, not just the variables | A reader should understand each chart without extra explanation |
| Titles generated from the data | The text always matches the numbers |
| Orange and blue (Okabe-Ito) | Distinguishable under common colour-vision deficiencies; avoids red with green |
| One palette, colour used for meaning (meal time) | Colour should carry information, not decorate |
| Bar chart baseline fixed at zero | Bar heights are only honest when the baseline is zero |
| No pie or 3D charts | They make values hard to compare |
| Dollar signs escaped in matplotlib titles | Prevents mathtext from corrupting the title |
| Single-hue heatmap with a fixed 0 to 1 range | Easy to read; stops colours from exaggerating weak correlations |
| Offline web app with no libraries | Easy to share and demo; no dependencies or network |
| Bundled `tips.csv` | The script still runs if the seaborn download fails |
| Small-sample guard in the app | Avoids confident-looking charts built from a handful of meals |

## 12. Data dictionary
| Column | Type | Description |
|---|---|---|
| total_bill | number (USD) | Bill for the meal |
| tip | number (USD) | Tip given |
| sex | text | Gender of the person paying (present in the data, not used in the charts) |
| smoker | Yes / No | Whether the party included smokers |
| day | Thur / Fri / Sat / Sun | Day of the meal |
| time | Lunch / Dinner | Meal time |
| size | integer (1 to 6) | Party size |
| tip_pct | number | Added by `viz.py`: `tip / total_bill × 100` |

There are no missing values. The web app embeds each meal as `[total_bill, tip, smoker, day, time, size]`.

## 13. Customising

**Change the palette**
```python
# viz.py
PAL = {"Lunch": "#CC79A7", "Dinner": "#009E73"}   # any colour-blind-safe pair
```
and the matching `TC` object in `app_template.html`, then rerun `viz.py` and `build_html.py`.

**Change the number of histogram bins:** edit `bins=20` in `viz.py` (the web app uses $5 bins, set in the `hist` function).

**Change the dashboard layout:** the 2 by 2 grid takes the four chart keys listed in `zip(axes.ravel(), ["hist", "box", "scatter", "heat"])` in `charts()`. Swap in `"bar"` to include it.

**Use another dataset:** replace `load()` with your own loader and rename the columns used in `draw`. For the web app, change the row builder in `build_html.py` and the field indexes in `app_template.html` (0 bill, 1 tip, 2 smoker, 3 day, 4 time, 5 size).

**Change the variables on the heatmap:** edit the column list in the `heat` entry in `viz.py`, and the `N` and `I` arrays in the web app's `heat` function.

## 14. Reproducibility
- **No randomness:** the dataset is fixed and every statistic is deterministic, so reruns give identical numbers and images (apart from matplotlib version differences in fonts or spacing).
- **Tested environment:** Python 3.12 with seaborn 0.13.2. `errorbar=None` in the bar chart needs seaborn 0.12 or newer.
- **Pinning:** if you need bit-for-bit identical images, pin package versions in `requirements.txt` with `pip freeze`.

## 15. Verification
- `python viz.py` runs end to end and writes six images and `takeaways.md`.
- The web app was opened in a real headless Chromium browser with **zero page errors**.
- Filters were checked against the data: Sat + Dinner gives 87 meals, and Fri + Lunch + Smoker gives 6 meals and triggers the small-sample behaviour for the 5-meal threshold only when fewer than 5 remain.
- Visual review found one bug, now fixed: dollar signs in titles wer
