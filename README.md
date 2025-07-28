# Trending YouTube Video Statistics — EDA

**Author:** Jonas Silva
**Email:** eng.jonas.s@gmail.com

An exploratory data analysis of YouTube trending videos across **10 countries** (US, CA, GB, DE, FR, IN, JP, KR, MX, RU) covering **November 2017 – June 2018**.

---

## Project Structure

```
YouTube_Trending/
├── YouTube_Trending_EDA.ipynb          ← Main analysis notebook
├── TrendingYouTubeVideoStatistics/     ← Raw data (CSV + JSON files)
│   ├── USvideos.csv
│   ├── US_category_id.json
│   └── … (one CSV + one JSON per country)
├── README.md
└── GEMINI.md                           ← AI instruction context
```

---

## Dataset

The analysis uses the [Kaggle Trending YouTube Video Statistics](https://www.kaggle.com/datasets/datasnaek/youtube-new) dataset.

| Field | Description |
|---|---|
| `video_id` | Unique YouTube video identifier |
| `trending_date` | Date the video appeared on the trending list (format `YY.DD.MM`) |
| `title` | Video title |
| `channel_title` | Name of the channel |
| `category_id` | Numeric category ID (mapped via `*_category_id.json`) |
| `publish_time` | ISO 8601 publish timestamp |
| `tags` | Pipe-separated tags |
| `views` / `likes` / `dislikes` / `comment_count` | Engagement metrics |
| `comments_disabled` / `ratings_disabled` | Content restriction flags |
| `video_error_or_removed` | Whether the video was taken down |
| `description` | Video description text |

**File encodings:** UTF-8 for US/CA/GB/DE/FR/IN; Latin-1 for JP/KR/MX/RU.

---

## Notebook Sections

### 1 — Data Loading and Statistics
All 10 country CSVs and their category JSON files are loaded and combined into a single DataFrame (~400 K raw rows). Baseline statistics are captured before cleaning.

### 2 — Data Cleaning
Includes date parsing, type casting engagement columns to `int64`, mapping category IDs to names, dropping removed videos, and removing duplicates on `(video_id, country_code, trending_date)`.

### 3 — Feature Engineering
New features derived from the cleaned data:
- `days_to_trend`: Days between publish and first trending appearance.
- `like_ratio`: `likes / (likes + dislikes)`.
- `engagement_rate`: `(likes + dislikes + comments) / views`.
- `tag_count`: Number of tags per video.

### 4 — Visualisations
Primary palette is based on YouTube brand reds (`#CC0000` → `#FFEBEE`).

| # | Chart type | What it shows |
|---|---|---|
| 1 | **Pie Chart** | Global distribution of trending entries by country |
| 2 | **Lollipop** | Top 12 categories by trending appearances |
| 3 | **Heatmap** | Category share per country (% of total) with top-aligned labels |
| 4 | **Horizontal Bar Chart** | Top 15 most trending channels |
| 5 | **Box plot** (log scale) | View count distribution by country |
| 6 | **Bubble chart** | Category engagement landscape (engagement rate × like ratio × median views) |
| 7 | **Violin plot** | Distribution of "Days from Publish to First Trending" (Capped at 15 days) |
| 8 | **Correlation heatmap** | Engagement metrics correlation matrix |
| 9 | **Dumbbell plot** | Comments vs ratings disabled — by country (Range: 0 - 7.3%) |

---

## Key Features

- **Statistical Rigor:** Uses log-scaling for highly skewed metrics (views) and violin plots to visualize full density distributions.
- **Custom Aesthetics:** Fully customized Seaborn/Matplotlib charts following the YouTube brand identity.
- **Dumbbell Analysis:** Unique visualization of content restriction patterns (comments/ratings) across different global markets.

---

## Requirements

```bash
pip install pandas numpy matplotlib seaborn
```

---

## Running the Notebook

This project is optimized for **Visual Studio Code** with the **Jupyter Extension**:

1.  Open the folder in VS Code.
2.  Open `YouTube_Trending_EDA.ipynb`.
3.  Select your Python kernel (Python 3.11+ recommended).
4.  Click **"Run All"** to execute the analysis.

Data paths are relative to the notebook location, so ensure the `TrendingYouTubeVideoStatistics/` folder is present.
