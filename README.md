<p align="center">
  <img src="Amazon-Prime-Video-Logo.png" alt="Amazon Prime Video logo" width="260">
</p>

# Amazon Prime Video Dashboard (Power BI)

A single-page Power BI dashboard that explores the Amazon Prime Video catalogue: how many titles it has, how they split between movies and TV shows, and how they spread across ratings, genres, release years and countries.
<p align="center">
    <img src="amazon dashboard.png" alt="Amazon Prime Video logo">

</p>

## Contents

- [Dashboard overview](#dashboard-overview)
- [Key insights](#key-insights)
- [Dataset](#dataset)
- [Project structure](#project-structure)
- [Getting started](#getting-started)
- [How it is built](#how-it-is-built)
- [Known limitations](#known-limitations)
- [Possible improvements](#possible-improvements)

## Dashboard overview

### Headline cards

| Card | Value shown | What it counts |
|---|---|---|
| Total Titles | 9655 | Distinct `title` values |
| Total Ratings | 25 | Distinct `rating` values, including blank |
| Total Genres | 519 | Distinct `listed_in` genre *combinations* |
| Total Directors | 5771 | Distinct `director` entries, including blank and co-director groups |
| Start Date | 1920 | Earliest `release_year` |
| End Date | 2021 | Latest `release_year` |

### Visuals

| Visual | Type | Question it answers |
|---|---|---|
| Total Shows by Country | Map | Where are titles produced? |
| Total Shows by Release Year | Area chart | How does release year vary for movies and TV shows? |
| Ratings by Total Shows | Bar chart | Which age ratings are most common? |
| Movies and TV Shows | Donut chart | What is the content mix? |
| Genres by Total Shows | Bar chart | Which genre combinations are most common? |

## Key insights

Calculated from `amazon_prime_titles.csv`:

- **Movies dominate:** 7,814 movies (80.8%) and 1,854 TV shows (19.2%).
- **The catalogue skews recent:** about 68% of titles were released in 2011 or later, and 2021 has the most (1,442).
- **Most common ratings:** 13+ (2,117), 16+ (1,547), ALL (1,268) and 18+ (1,243).
- **Most common genres** (a title can have several): Drama (3,687), Comedy (2,099), Action (1,657), Suspense (1,501) and Kids (1,085).
- **Countries, where recorded:** the United States (334) and India (246) appear most often. Only 7% of titles have a country, so this does not describe the whole catalogue.

## Dataset

**File:** `amazon_prime_titles.csv`, with 9,668 records and 12 columns.

**Source:** it appears to be [Amazon Prime Movies and TV Shows](https://www.kaggle.com/datasets/shivamb/amazon-prime-movies-and-tv-shows) by Shivam Bansal on Kaggle. Check the licence there before redistributing it.

| Column | Description | Missing values |
|---|---|---|
| `show_id` | Unique ID | 0 |
| `type` | Movie or TV Show | 0 |
| `title` | Title name | 0 |
| `director` | Director(s) | 2,083 |
| `cast` | Main cast | 1,233 |
| `country` | Production country or countries | 8,996 |
| `date_added` | Date added to Prime Video | 9,513 |
| `release_year` | Original release year | 0 |
| `rating` | Age or content rating | 337 |
| `duration` | Minutes (movies) or seasons (TV) | 0 |
| `listed_in` | Genre(s), comma-separated | 0 |
| `description` | Short synopsis | 0 |

## Project structure

```
Amazon-Prime-Video-Dashboard-Using-PowerBi/
├── Amazon Prime Video Dashboard.pbix   # Power BI report and data model
├── amazon_prime_titles.csv             # Source data
├── amazon dashboard.png                # Dashboard screenshot
├── Amazon-Prime-Video-Logo.png         # Logo used in the report
└── README.md                           # Project documentation
```

## Getting started

### Requirements

- A recent version of [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (Windows)
- An internet connection for the map visual

### Open the dashboard

1. Clone or download this repository.
2. Open `Amazon Prime Video Dashboard.pbix` in Power BI Desktop. The saved data is already included.

### Refresh the data

The report points to a file path on the original author's computer, so change it before refreshing:

1. Go to **Home → Transform data → Data source settings**.
2. Select **Change Source** and choose your copy of `amazon_prime_titles.csv`.
3. Select **Close**, then **Apply changes** or **Refresh**.

## How it is built

```mermaid
flowchart LR
    A[CSV file] --> B[Power Query: promote headers, set types] --> C[Data model] --> D[Dashboard]
```

- **Power Query:** loads the CSV as UTF-8, promotes the header row and sets column types.
- **Data model:** one table, `amazon_prime_titles`, plus Power BI's automatic date table linked to `date_added`.
- **Calculations:** no custom DAX measures; the visuals use built-in aggregations.
- **Design:** 1280 × 720 page with a dark navy background (`#0F1C26`), light cards and a blue accent (`#04AAE3`).

## Known limitations

- **Extra rows on import:** the saved model has 9,687 rows, 19 more than the CSV's 9,668 records. The query uses `QuoteStyle.None`, so line breaks inside quoted text start new rows. To fix it, change `QuoteStyle.None` to `QuoteStyle.Csv` in **Advanced Editor** and refresh. Card values may then change, so update the screenshot.
- **Sparse columns:** `country` and `date_added` are mostly empty.
- **Combined values:** genres, directors and countries are not split. The CSV has 31 individual genres, compared with the 519 combinations on the card.
- **Mixed rating systems:** values such as `16`, `16+` and `AGES_16_` are counted separately.
- **Static snapshot:** release years end in 2021.

## Possible improvements

- Split multi-value columns into separate genre, director and country tables.
- Standardise rating labels.
- Add slicers for type, year and rating.
- Rename "Start Date" and "End Date" to "Earliest Release" and "Latest Release".
- Correct the "Moveis and TV Shows" typo in the donut chart title.

---

*This is an independent analytics project and is not affiliated with or endorsed by Amazon.*
