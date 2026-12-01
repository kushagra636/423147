# Exploratory Data Analysis (EDA) of IPL Matches (2008–2023)

## Project Overview

The Indian Premier League (IPL) is a fast-paced T20 cricket league. This project uses ball-by-ball IPL data from **2008 to 2023** to explore batting and bowling performance, match outcomes, season-wise trends, and venue statistics through Exploratory Data Analysis (EDA).

The analysis is performed in Python using Pandas, NumPy, Matplotlib, and Seaborn. The notebook includes data cleaning, feature engineering, aggregations, and visualizations to identify patterns across IPL seasons.

## Objectives

- Explore and understand the ball-by-ball dataset.
- Clean inconsistent venue, team, and player names.
- Handle missing values and check for duplicate records.
- Correct data types and create analysis-ready features.
- Compare batting and bowling performance across seasons.
- Examine match outcomes and team title counts.
- Explore IPL match distribution across venues.

## Analyses Included

The Jupyter Notebook investigates the following questions:

1. **Season-wise highest run scorer (Orange Cap analysis):** Find the batter with the most runs in each season.
2. **Season-wise six hitters:** Identify the batter with the most sixes in each season.
3. **Season-wise highest wicket taker (Purple Cap analysis):** Find the bowler with the most wickets in each season.
4. **Season-wise dot-ball leaders:** Identify the bowler who delivered the most dot balls in each season.
5. **Highest target by season:** Compare the highest target score recorded in each season.
6. **Lowest target by season:** Compare the lowest target score recorded in each season.
7. **IPL titles by team:** Count titles based on the winner recorded for each season's final match.
8. **Batting first vs. chasing:** Compare the season-wise win percentages for teams batting first and teams chasing.
9. **Fastest fifty by season:** Identify the batter who reached at least 50 cumulative runs in the fewest balls in each season.
10. **Most-used venues:** Find the venues that hosted the greatest number of distinct IPL matches.

> The results depend on the dataset supplied to the notebook. The README describes the analyses implemented in the notebook and does not assert specific statistical findings.

## Dataset

The notebook expects a CSV file named:

```text
ball_by_ball_ipl.csv
```

The dataset should contain ball-by-ball IPL records for the seasons being studied (2008–2023). The notebook loads it with:

```python
df = pd.read_csv('/content/ball_by_ball_ipl.csv', index_col=0)
```

Update this path if the CSV is stored somewhere else on your computer.

### Important fields used

| Column | Description |
|---|---|
| `Match ID` | Unique identifier for a match |
| `Date` | Date on which the match was played |
| `Venue` | Stadium or venue |
| `Bat First` | Team batting first |
| `Bat Second` | Team batting second |
| `Innings` | Innings number |
| `Over`, `Ball` | Over and delivery information |
| `Batter` | Batter facing the delivery |
| `Non Striker` | Batter at the non-striker's end |
| `Bowler` | Bowler delivering the ball |
| `Batter Runs` | Runs scored by the batter from the delivery |
| `Extra Runs` | Additional runs, such as wides or no-balls |
| `Runs From Ball` | Total runs scored from the delivery |
| `Extra Type` | Type of extra, if any |
| `Wicket` | Indicates whether a wicket fell |
| `Method` | Dismissal method |
| `Player Out` | Name of the dismissed player |
| `Innings Runs` | Cumulative innings score |
| `Innings Wickets` | Wickets lost in the innings |
| `Target Score` | Target score, where applicable |
| `Runs to Get` | Runs required during a chase |
| `Balls Remaining` | Balls remaining in the innings |
| `Winner` | Match-winning team |
| `Chased Successfully` | Indicates whether the target was successfully chased |

The notebook also refers to additional player-level fields such as `Player Out Runs`, `Player Out Balls Faced`, and `Valid Ball`. Ensure the supplied CSV contains every column referenced by the notebook.

## Technology Stack

- **Python** — programming language
- **Jupyter Notebook** — interactive analysis environment
- **Pandas** — data loading, cleaning, grouping, and aggregation
- **NumPy** — numerical operations
- **Matplotlib** — charts and plots
- **Seaborn** — statistical data visualizations

## Project Structure

A suggested folder structure is:

```text
ipl-eda/
│
├── Exploratory Data Analysis (EDA) of IPL Matches (2008-2023).ipynb
├── ball_by_ball_ipl.csv
└── README.md
```

Keep the dataset in the project folder, or update the CSV path in the notebook to match its actual location.

## Installation and Setup

### 1. Clone or download the project

If the project is hosted on GitHub, clone it with:

```bash
git clone <your-repository-url>
cd <repository-folder>
```

Alternatively, download the repository and open its folder.

### 2. Create and activate a virtual environment (optional)

**Windows PowerShell:**

```powershell
python -m venv venv
.\venv\Scripts\Activate.ps1
```

**macOS / Linux:**

```bash
python3 -m venv venv
source venv/bin/activate
```

### 3. Install dependencies

```bash
python -m pip install pandas numpy matplotlib seaborn jupyter
```

### 4. Start Jupyter Notebook

```bash
jupyter notebook
```

Open the IPL EDA notebook in the browser.

### 5. Add the dataset

Place `ball_by_ball_ipl.csv` in the project folder. If you are running the notebook locally, change the loading cell to:

```python
df = pd.read_csv('ball_by_ball_ipl.csv', index_col=0)
```

If the file is in another folder, provide its correct path.

### 6. Run the notebook

Run the notebook cells in order, starting with library imports and data loading. The notebook performs data inspection, cleaning, feature engineering, and the analyses listed above.

## Data Preparation Performed

The notebook includes these preparation steps:

- Standardizes selected venue names.
- Renames historical team names such as `Delhi Daredevils` to `Delhi Capitals` and `Kings XI Punjab` to `Punjab Kings`.
- Removes leading/trailing spaces and standardizes player-name capitalization.
- Inspects missing values and fills selected fields:
  - `Method` with `Not Out`
  - `Player Out` with `None`
  - `Player Out Runs`, `Player Out Balls Faced`, and `Runs to Get` with `0`
- Checks for duplicate rows.
- Converts `Match ID` to string and `Date` to datetime.
- Converts selected numeric and Boolean columns to appropriate data types.

## Feature Engineering

The notebook creates the following features:

| Feature | Meaning |
|---|---|
| `Year` | Season year extracted from `Date` |
| `is_six` | 1 when `Batter Runs` equals 6, otherwise 0 |
| `bowler_wickets` | 1 for the dismissal methods listed in the notebook (`bowled`, `caught`, `lbw`, `stumped`, `caught and bowled`, `hit wicket`) |
| `is_dot_ball` | 1 when the delivery has zero runs, zero extras, and is marked as a valid ball |

## Notes and Limitations

- This is an exploratory analysis project; results are descriptive and do not establish causal relationships.
- The accuracy of every result depends on the completeness and consistency of the source CSV.
- The notebook's title-count calculation identifies the final match using the maximum `Match ID` within each year. This assumes match IDs are ordered in a way that makes this the final match.
- The fastest-fifty calculation uses cumulative batter runs and a delivery count within each match. Review the ball-counting logic if you need an official balls-faced statistic.
- The wicket analysis counts only the dismissal methods explicitly listed in the notebook. Other dismissal types, such as run outs, are not included in that bowler-wicket feature.
- Missing values should be interpreted according to the meaning of each field; a missing value does not always mean an error.

## Future Improvements

- Add batting average, strike rate, and boundary percentage analysis.
- Add bowling economy, bowling average, and strike rate analysis.
- Compare powerplay, middle-over, and death-over performance.
- Analyze team performance by season and head-to-head matchups.
- Explore toss decisions and venue-specific chasing trends.
- Add interactive dashboards using Plotly or Streamlit.
- Validate derived statistics against official IPL records.

## Author

**Kushagra shukla**

If you use this project in a portfolio or academic submission, add your name, repository link, dataset source, and any required dataset attribution here.
