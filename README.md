<div align="center">

# 🏏 IPL: Does Winning the Toss Win the Match?

### A Python analysis of 1,243 IPL matches, 2008 to 2026

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?logo=pandas&logoColor=white)
![Matches](https://img.shields.io/badge/Matches-1%2C243-4A4A4A)
![Status](https://img.shields.io/badge/Status-Complete-2E7D32)

![Run scoring by season](images/run-trend.png)

</div>

---

## 📌 Table of contents
1. [Question](#-question)
2. [Key findings](#-key-findings-at-a-glance)
3. [Charts](#-charts)
4. [Method and validation](#-method-and-validation)
5. [Dataset and cleaning](#️-dataset-and-cleaning)
6. [Limitations](#️-limitations)
7. [Run it](#-how-to-run)

---

## 🎯 Question
Commentators often treat the coin toss as decisive. Does the data support that?

## ⚡ Key findings at a glance

| | Finding | Number |
|---|---|---|
| 🪙 | **No clear toss advantage** | 628 of 1,218 (51.6%), p ≈ 0.29 |
| 🏃 | **Captains prefer to field** | 825 of 1,243 (66.4%) |
| 🎯 | **Chasing wins more often** | 660 vs 558 (54.2%) |
| 📈 | **Scoring has risen** | 286.1 runs (2009) to 376.6 (2026) |
| 🏆 | **Most wins under one team name** | Mumbai Indians, 155 |

---

## 📊 Charts

### 1️⃣ Toss decision
![Toss decision](images/toss-decision.png)

### 2️⃣ Defending vs chasing
![Defending vs chasing](images/defend-vs-chase.png)

### 3️⃣ Team wins
![Team wins](images/team-wins.png)

### 4️⃣ Players and venues
![Player of the match](images/player-of-match.png)
![Venues](images/venues.png)

---

## 🧮 Method and validation
Let $p$ be the probability that the toss winner wins a completed match.

$$H_0: p = 0.5 \qquad H_1: p \neq 0.5$$

Exact binomial test: 628 successes in 1,218 matches, p ≈ 0.29, 95% confidence interval about 48.7% to 54.4%. The data do not show a toss advantage. This is not proof that there is none.

## 📏 Assumptions
Matches are treated as independent with the same $p$. Differences between venues, seasons and teams could break this.

## 🗂️ Dataset and cleaning

| Item | Detail |
|---|---|
| Source | [IPL year-wise dataset 08-26](https://www.kaggle.com/datasets/yusufmurtaza01/ipl-dataset-year-wise) by yusufmurtaza01 (Kaggle) |
| Size | 1,243 rows × 31 columns |
| Used | 1,218 completed matches for win analysis (16 ties and 9 no results removed) |
| Missing values | `winner` 25 (ties and no results), `player_of_match` 9, `match_number` 74 |

## ⚠️ Limitations
- Renamed teams and duplicate venue names are not merged (for example, Wankhede appears twice).
- 51 matches have the city `Unknown`.
- Rain-shortened matches are not separated in the run averages.
- Causes of the scoring rise were not tested.

## 📁 Repository structure
```
ipl-toss-analysis/
├── notebooks/ipl_toss_analysis.ipynb
├── images/
├── requirements.txt
└── README.md
```

## 💻 How to run
1. `pip install -r requirements.txt`
2. Download the dataset and save it as `notebooks/ipl_comprehensive_dataset.csv`
3. Open the notebook and run all cells

## 🤖 AI use
I used AI to help draft the README, review the notebook and suggest the binomial test. I ran the code and checked the results.
---

<div align="center">

**Built by Vishal Shukla** · [LinkedIn]((https://www.linkedin.com/in/vishalashukla)) · [GitHub](https://github.com/vishal-shukla89)

</div>
