# Website Traffic Dashboard

A Power BI dashboard that analyzes website traffic: visitors, sessions, traffic sources, and engagement trends.

## Overview

This project helps answer questions such as:

- How much traffic does the website receive over time?
- Which sources (organic, direct, referral, social) bring the most visitors?
- Which pages perform best?
- How do bounce rate and session duration change over time?

## Project Structure

```
Website_Traffic.pbip              # Power BI project file (open this)
Website_Traffic.Report/           # Report pages and visuals
Website_Traffic.SemanticModel/    # Data model, tables, measures
```

## Requirements

- Power BI Desktop (latest version)
- Power BI Project (.pbip) support enabled:
  File > Options and settings > Options > Preview features > Power BI Project (.pbip) save option

## How to Open

1. Clone or download this repository:
   git clone https://github.com/<your-username>/<repo-name>.git
2. Double-click `Website_Traffic.pbip` to open it in Power BI Desktop.
3. If prompted, refresh the data.

## Data Source

- Source: (e.g., Google Analytics export, CSV file, SQL database)
- Refresh: (manual / scheduled)
- Notes: (any setup needed, such as updating the file path under Transform data > Data source settings)

## Key Metrics

| Metric | Description |
|---|---|
| Sessions | Total number of visits |
| Users | Unique visitors |
| Bounce Rate | Share of single-page sessions |
| Avg. Session Duration | Average time spent per session |

## Author

Varad Basa

