# 🧹 Cleaning Supply Partner Performance Analysis — Dubai, UAE

> A Category Manager case study analysing **26,730 hourly-cleaning bookings** over two months to measure partner performance on **ratings** and **utilisation**, and to recommend steps to improve both.

![Excel](https://img.shields.io/badge/Excel-Analysis-217346?logo=microsoftexcel&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-Optional-4479A1?logo=postgresql&logoColor=white)
![Status](https://img.shields.io/badge/status-in%20progress-orange)

---

## 📌 Table of Contents
- [Business Context](#-business-context)
- [The Task](#-the-task)
- [Key Questions](#-key-questions)
- [Repository Structure](#-repository-structure)
- [Dataset](#-dataset)
- [Data Profile](#-data-profile)
- [Data Quality Notes](#-data-quality-notes)
- [Approach](#-approach)
- [Metrics & Definitions](#-metrics--definitions)
- [How to Reproduce](#-how-to-reproduce)
- [Deliverables](#-deliverables)
- [Author](#-author)

---

## 🏢 Business Context
The platform sells **hourly cleaning services (2 / 3 / 4 / 5-hour slots)** to customers in Dubai. Cleaners are **not directly employed** by the platform. They are supplied by partner companies, so service quality depends on how well each partner manages its people.

To protect customer experience and partner earnings, the Category Manager needs to know which partners and cleaners perform well, and which need support.

## 🎯 The Task
Using a fictional dataset of bookings from **1 Apr 2021 to 30 May 2021**, build a short presentation (5–6 slides, per the brief) covering past performance and the steps to improve it.

Performance is judged on two metrics:

| # | Metric | What it tells us |
|---|--------|------------------|
| 1 | **Utilisation**: average duration a cleaner works per day | How well cleaner capacity is used |
| 2 | **Rating**: average rating per cleaner and per company | Quality of service delivered |

## ❓ Key Questions
1. **Ratings:** How have ratings looked over the two months at cleaner and company level? What patterns exist (think ratings *and* repeat bookings), and how can the overall average rating be improved?
2. **Utilisation:** How has utilisation looked at cleaner and company level? What patterns exist, and how can more hours be fitted into the **10:00–22:00** working window?

## 📁 Repository Structure
```
cleaning-supply-performance-analysis/
├── data/
│   └── CM_CleaningSupply_Data.xlsx          # Raw booking data (sheet: data_set)
├── docs/
│   └── CM_CleaningSupply_Assignment_Brief.pdf   # Original assignment brief
├── .gitignore
└── README.md
```
Analysis workbooks, charts and the final slide deck will be added under `analysis/` and `presentation/` as they are completed.

## 🗂️ Dataset
**File:** `data/CM_CleaningSupply_Data.xlsx` · **Sheet:** `data_set` · **Rows:** 26,730 · **Columns:** 8

| Column in file | Meaning | Type |
|---|---|---|
| `Unqiue Booking ID` | System identifier for each job (spelled this way in the source file) | Text |
| `Booking Date` | Date of the booking | Date |
| `Booking Time` | Start time of the booking | Time |
| `NAME` | Cleaner (professional) name | Text |
| `Company Code` | Code of the partner company the cleaner belongs to | Text |
| `Booking Time.1` | **Booking type** (the header is duplicated in the file): `First Time` = client is trying the cleaner for the first time, `Repeat` = client booked the same cleaner again | Category |
| `RATING` | Client rating for the job, 1 (worst) to 5 (best) | Number |
| `DURATION` | Job duration in hours | Number |

## 🔎 Data Profile
| Item | Value |
|---|---|
| Bookings | 26,730 |
| Date range | 1 Apr 2021 – 30 May 2021 |
| Unique cleaners | 246 |
| Partner companies | 9 (AA, AH, HA, JZ, KL, MW, NS, ST, WP) |
| Bookings with a rating | 9,808 |
| Bookings without a rating | 16,922 |
| First Time vs Repeat | 13,926 vs 12,804 |
| Job durations seen (hrs) | 2, 2.5, 3, 3.5, 4, 5, 6 (2 hrs is the most common, at 16,384 jobs) |

**Bookings by company**

| Company | Bookings |
|---|---|
| WP | 7,728 |
| JZ | 6,660 |
| AA | 4,055 |
| KL | 2,756 |
| AH | 2,087 |
| ST | 1,585 |
| HA | 712 |
| MW | 659 |
| NS | 488 |

**First look at ratings by booking type (rated jobs only)**

| Booking type | Rated jobs | Avg rating |
|---|---|---|
| First Time | 5,437 | 4.47 |
| Repeat | 4,371 | 4.85 |

Repeat bookings carry noticeably higher ratings than first-time bookings, which supports using repeat rate as a quality signal.

## ⚠️ Data Quality Notes
Checked before analysis. Handle these explicitly so results are not distorted:

- **Missing ratings:** 16,922 of 26,730 bookings (about 63%) have no rating. Averages should use rated jobs only, and the rating coverage per company should be reported alongside them.
- **Duplicate booking IDs:** 8 repeated IDs, of which 4 are fully duplicated rows. Review and de-duplicate before counting.
- **Column naming:** `Unqiue Booking ID` is misspelled and the booking type column is headed `Booking Time.1`. Rename on import.

## 🛠️ Approach
1. **Clean:** rename columns, remove duplicates, parse dates and times, flag unrated jobs.
2. **Ratings:** average rating by cleaner and by company, rating distribution, and the First Time vs Repeat split.
3. **Utilisation:** daily hours worked per cleaner (sum of `DURATION` per cleaner per day), compared against the 12-hour window (10:00–22:00), then rolled up by company.
4. **Patterns:** weekday and time-slot effects, high and low performers, company-level gaps.
5. **Recommendations:** targeted actions for ratings (coaching, quality checks, partner scorecards, incentives) and utilisation (slot scheduling, gap filling, demand matching).
6. **Present:** a short, simple deck with clear charts, as the brief asks.

## 📐 Metrics & Definitions
- **Average rating** = mean of `RATING` across rated jobs, for a cleaner or company.
- **Daily utilisation (hrs)** = total `DURATION` a cleaner works on a day, averaged over their working days.
- **Repeat rate** = share of bookings with type `Repeat`, used as a customer-loyalty proxy for quality.

## ▶️ How to Reproduce
```bash
git clone https://github.com/<your-username>/cleaning-supply-performance-analysis.git
cd cleaning-supply-performance-analysis
```
Open `data/CM_CleaningSupply_Data.xlsx` in Excel or Google Sheets and build the analysis with pivot tables, or load it into SQL or Python:

```python
import pandas as pd

df = pd.read_excel("data/CM_CleaningSupply_Data.xlsx", sheet_name="data_set")
df = df.rename(columns={"Unqiue Booking ID": "booking_id", "Booking Time.1": "booking_type"})
print(df.shape)
```

## 📦 Deliverables
- [x] Data and assignment brief organised in the repo
- [ ] Cleaned dataset and pivot analysis
- [ ] Rating analysis (cleaner and company level)
- [ ] Utilisation analysis (cleaner and company level)
- [ ] Final presentation (5–6 slides)

## 👤 Author
**Manak Singh**
Analyst · Chemical Engineering (BIT Mesra) · Data analytics in SQL, Power BI and advanced Excel

🔗 GitHub: [@your-username](https://github.com/your-username)

---
*The dataset is fictional and provided as part of an assignment. It is used here for learning and portfolio purposes only.*
