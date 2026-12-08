# 🏅 120 Years of Olympic History: Which Countries and Sports Dominate?

![Power BI](https://img.shields.io/badge/Power%20BI-Interactive%20Dashboard-F2C811?logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-Measures%20%26%20Columns-5B4A94)
![Power Query](https://img.shields.io/badge/Power%20Query-Data%20Cleaning-A794E0)
![Dataset](https://img.shields.io/badge/Data-Kaggle%20(CC0)-E2B94F)

A **Power BI** project that explores every modern Olympic Games from **Athens 1896 to Rio 2016** and answers one question: **which countries, sports and athletes have dominated, and how has the Games changed?** The dashboard covers 135,571 athletes, 209 countries, 66 sports and 18,905 medals.

![Dashboard](powerbi/Olympics_120_Years_Dashboard.png)

---

## 🎯 Business Question

The Olympics is the biggest sporting event in the world, and 120 years of results hide many stories. This project finds:

- 🌍 Which countries have won the most medals, and how concentrated is success?
- 🏊 Which sports hand out the most medals?
- ⭐ Who are the most decorated athletes of all time?
- 📈 How have participation and women's representation grown over 120 years?

---

## 🔑 Key Findings

| # | Finding | Evidence |
|---|---|---|
| 1 | **The USA leads the medal table** | 2,823 medals (1,131 gold), **14.9%** of all medals ever awarded |
| 2 | **Five nations take over two fifths of all medals** | USA, Russia, Germany, UK and France hold **43.9%** |
| 3 | **Athletics and Swimming are the medal factories** | 3,003 and 1,685 medals: together **24.8%** of the total |
| 4 | **Michael Phelps stands alone** | 28 medals, 23 of them gold; next is Larysa Latynina with 18 |
| 5 | **The Games exploded in size** | 176 athletes in 1896 to 11,179 in 2016 (Summer), about **63 times** more |
| 6 | **Women's share grew from zero to near parity** | 0% in 1896 to **45.0%** at Rio 2016 (Summer Games) |
| 7 | **The 2000s were the peak decade** | 3,294 medals, followed by 2,488 in the 2010s |
| 8 | **Summer dominates medal counts** | Summer 84.9% (16,052) against Winter 15.1% (2,853) |

---

## 🧰 Tools and Workflow

| Stage | Tool | What was done |
|---|---|---|
| 1️⃣ Clean | **Power Query** | Data types, `NA` handled as blanks, `Medal` set to `No Medal` where empty, column profiling |
| 2️⃣ Model | **Power BI Desktop** | `olympics` linked to `noc_regions` (many-to-one on `NOC`) |
| 3️⃣ Calculate | **DAX** | Calculated columns (`Country`, `MedalKey`, `Decade`) and measures (medals, athletes, rank, women's share) |
| 4️⃣ Visualise | **Power BI Desktop** | One-page royal purple and gold dashboard with 4 slicers, 7 KPI cards and 7 visuals |

---

## 📦 Dataset

- **Source:** [120 years of Olympic history: athletes and results, Kaggle](https://www.kaggle.com/datasets/heesoo37/120-years-of-olympic-history-athletes-and-results)
- **Licence:** CC0 (public domain)
- **Creator:** Randi H. Griffin (data originally scraped from Sports-Reference.com)
- **Files:** `athlete_events.csv` (271,116 rows, 15 columns: `ID, Name, Sex, Age, Height, Weight, Team, NOC, Games, Year, Season, City, Sport, Event, Medal`) and `noc_regions.csv` (230 rows: `NOC, region, notes`)
- **Period:** Athens 1896 to Rio 2016, 51 Games (Summer and Winter)

> Griffin, R. (2018). *120 years of Olympic history: athletes and results* [Dataset]. Kaggle.

The raw files are not stored in this repository because of their size. Download them from the Kaggle link above.

---

## 🧹 Data Cleaning and Modelling

Cleaning was done in **Power Query**, and the rest in the Power BI data model.

1. Promoted headers and set the correct data types.
2. `NA` in `Age`, `Height` and `Weight` became blanks, so averages are not distorted.
3. `NA` in `Medal` became **No Medal**, so medal winners are easy to filter.
4. Loaded `noc_regions.csv` and created a **many-to-one relationship** `olympics[NOC]` to `noc_regions[NOC]`.
5. Added calculated columns:
   - **Country** takes the `region` name, so the Soviet Union and Russia merge, and East and West Germany merge into Germany. Four codes have no usable region and are fixed by hand (`SGP` to Singapore, `TUV` to Tuvalu, `ROT` to Refugee Olympic Team, otherwise `Unknown`).
   - **MedalKey** = `Games | Event | NOC | Medal`, so a team medal counts **once**, not once per athlete.
   - **Decade** = `INT(Year / 10) * 10`.

| | Rows |
|---|---|
| Raw data | 271,116 |
| Exact duplicate rows (kept) | 1,385 |
| After removing duplicates | 269,731 |

> **Why duplicates were left in:** every measure is a distinct count (athletes, medals, countries, sports, Games), so duplicate rows cannot change any result. The only row-based measure is the athlete medal ranking, and its top results (for example Phelps with 28 medals) match the official records.

---

## 📉 The Dashboard

Files: [`powerbi/Olympics_120_Years.pbix`](powerbi/Olympics_120_Years.pbix), [`powerbi/Olympics_120_Years_Dashboard.pdf`](powerbi/Olympics_120_Years_Dashboard.pdf) and [`powerbi/Olympics_120_Years_Dashboard.png`](powerbi/Olympics_120_Years_Dashboard.png)

| Section | What it shows |
|---|---|
| **4 slicers** | Season, Country, Sport and Year (range) |
| **7 KPI cards** | Medals 18,905 · Athletes 135,571 · Gold 6,195 · Countries 209 · Sports 66 · Games 51 · Women 25.1% |
| **Top 10 countries** | Stacked bar of Gold, Silver and Bronze, with the total at the end of each bar |
| **Top 10 sports** | Medals by sport |
| **Most decorated athletes** | Top 8 athletes ranked by total medals, then golds |
| **Athletes per Games** | Line chart, Summer and Winter, 1896 to 2016 |
| **Women's share** | Share of female athletes at each Games |
| **Medals by decade** | Column chart with the 2000s highlighted in gold |
| **Season split** | Donut: Summer against Winter medals |

Every slicer filters all visuals, so you can ask questions such as *"How did Japan do in Gymnastics after 1950?"*

### 🧮 Key DAX

```dax
Country =
VAR r = RELATED(noc_regions[region])
RETURN IF(NOT ISBLANK(r) && r <> "NA", r,
    SWITCH(olympics[NOC], "SGP", "Singapore", "TUV", "Tuvalu",
           "ROT", "Refugee Olympic Team", "Unknown"))

MedalKey =
IF(olympics[Medal] = "No Medal", BLANK(),
   olympics[Games] & "|" & olympics[Event] & "|" & olympics[NOC] & "|" & olympics[Medal])

Decade = INT(olympics[Year] / 10) * 10

Athletes = DISTINCTCOUNT(olympics[ID])
Medals = DISTINCTCOUNTNOBLANK(olympics[MedalKey])
Gold = CALCULATE([Medals], olympics[Medal] = "Gold")
Female Share = DIVIDE(CALCULATE(DISTINCTCOUNT(olympics[ID]), olympics[Sex] = "F"), [Athletes])

Athlete Medals = CALCULATE(COUNTROWS(olympics), olympics[Medal] <> "No Medal")
Athlete Gold = CALCULATE(COUNTROWS(olympics), olympics[Medal] = "Gold")
Athlete Score = [Athlete Medals] * 1000 + [Athlete Gold]
Rank = RANKX(ALLSELECTED(olympics[Name]), [Athlete Score], , DESC, Dense)
```

Two lessons from the build:
- `DISTINCTCOUNT` counts a blank as a value, so medals use `DISTINCTCOUNTNOBLANK`. Without it the card showed 18,906 instead of 18,905.
- In the athlete table, `Country` and `Sport` are measures (`MAX`), not columns. As columns they split one athlete into several rows and broke the ranking.

---

## 🗂️ Repository Structure

```
powerbi-olympics-120-years-analysis/
├── README.md
└── powerbi/
    ├── Olympics_120_Years.pbix
    ├── Olympics_120_Years_Dashboard.pdf
    └── Olympics_120_Years_Dashboard.png
```

## ▶️ How to Reproduce

1. Download `athlete_events.csv` and `noc_regions.csv` from the Kaggle link above.
2. Open Power BI Desktop and load both files. Use the first row as headers in `noc_regions`.
3. In Power Query, replace `NA` as described in the cleaning section, then **Close & Apply**.
4. In Model view, relate `olympics[NOC]` to `noc_regions[NOC]` (many to one).
5. Add the calculated columns and measures above, or open the `.pbix` directly.

---

## ⚠️ Limitations

- The data ends at **Rio 2016**. Tokyo 2020 and later Games are not included.
- There were no Games in 1916, 1940 and 1944 because of the World Wars, so the 1910s and 1940s decades are smaller.
- The dataset includes the **1906 Intercalated Games** and **Art Competitions (1912 to 1948)**, as recorded by the source. They are left in.
- Countries are grouped by the `region` field, so successor states are merged (for example the Soviet Union with Russia). This shows continuity of nations, not political history.
- A team medal counts once per `Games, Event, NOC and Medal`. If one country wins both bronze medals in a tied event, they count as one.
- Athlete medal counts include team events (such as relays), so each team member receives the medal.
- The source spells some names without special characters (for example *Ole Einar Bjrndalen*, whose *ø* is missing). Names are shown as in the dataset.
- `Age`, `Height` and `Weight` are missing for many older athletes, so they are not used in the dashboard.

---

## 👩‍💻 Author

**Imanathul Reyyan**
BSc Applied Data Analytics, University of Colombo

🔗 [LinkedIn](https://www.linkedin.com/in/imanathul-reyyan) · 🌐 [Portfolio](https://imanathulreyyan.github.io)

*Data: 120 years of Olympic history, Randi H. Griffin, Kaggle (CC0).*
