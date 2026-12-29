# Waste Management Analysis: Nigerian Cities

An end-to-end data analysis of how waste is disposed of across five Nigerian cities (Lagos, Abuja, Kano, Port Harcourt and Uyo). The project looks at how much waste is **recycled**, sent to **landfill**, or **illegally dumped**, and asks how far Uyo is behind the other cities.

**Tools used:** Excel · MySQL · Python · Power BI

---

## Business Questions

| # | Question | Tool |
|---|----------|------|
| 1 | Which city has the best recycling rate, and which has the worst illegal dumping? | Excel |
| 2 | Which type of waste is produced the most, and how is it disposed of? | Excel |
| 3 | Do recycling, landfill and illegal dumping change from month to month? | MySQL |
| 4 | How far behind is Uyo (AKSEPWMA) compared with the other four cities, and what would closing the gap look like? | Python |

---

## Key Findings

**1. Best and worst cities (Excel)**
- Lagos has the best recycling rate, at **40%**.
- Kano and Port Harcourt tie for the highest illegal dumping, at **29%**.
- Uyo is the weakest overall, with only **5% recycled** and **77% sent to landfill**.

**2. Most common waste type (Excel)**
- **Organic waste** is the largest category.
- Its disposal: **60% landfill, 24% recycled, 14% dumped**.

**3. Monthly trends (MySQL)**
- The query tracks the Recycled, Landfill and Illegal Dumping percentages together for each month, so all three outcomes can be compared over time instead of looking at dumping alone.
- See `mysql/` for the query.

**4. The Uyo gap (Python)**
- Uyo recycles **5.5%** of its waste, compared with an average of **27.6%** across the other four cities, a gap of **22.1 percentage points**.
- Uyo collected **114,937 kg** of waste. If it matched the average recycling rate of the other cities, about **25,375 kg (roughly 25 tonnes)** more waste would be recycled instead of going to landfill or being dumped.

---

## Data Cleaning

- The raw data was kept untouched in `data/raw`.
- One data entry error was found in the *Weight Collected* column, a value of **99999**. Instead of deleting the row, it was **filtered out** of the analysis and documented, so the original record stays traceable.
- The cleaned dataset is in `data/cleaned`.

---

## Dashboard

An interactive Power BI dashboard (`WMDB_Project.pbix`) brings the findings together. Screenshots are in the `images` folder.

---

## Repository Structure

```
waste-management-analysis/
├── data/
│   ├── raw/        Original dataset (unchanged)
│   └── cleaned/    Cleaned dataset used for analysis
├── excel/          Excel analysis (Questions 1 and 2)
├── mysql/          SQL queries (Question 3)
├── python/         Python analysis (Question 4)
├── powerbi/        Power BI dashboard file
└── images/         Dashboard screenshots
```

---

## How to Explore This Project

1. Start with the screenshots in `images/` to see the dashboard.
2. Open `data/raw` and `data/cleaned` to compare the data before and after cleaning.
3. Follow the analysis in `excel/`, `mysql/` and `python/`.
4. Open `powerbi/WMDB_Project.pbix` in Power BI Desktop to explore the dashboard.

---

## About Me

**Godswill Ekong Okono**, Data Analyst
Skills: Excel · MySQL · Power BI (DAX) · Python (developing)
LinkedIn: [linkedin.com/in/godswill-okono-a2051a301](https://linkedin.com/in/godswill-okono-a2051a301)
