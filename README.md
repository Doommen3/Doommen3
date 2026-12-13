# Devin Oommen

**Data engineering · Applied data science · Civic technology**

I build data tools in **Python, SQL and R**. I’ve been the person building a turnout model and the organizer knocking on doors. I’ve also been a news editor and a software tester at Unify One, where I helped investigate a medical device bug by tracing signals on a circuit board.

Founder of [Oommen & Company](https://devinoommen.com) · [LinkedIn](https://www.linkedin.com/in/devinoommen/) · [devin@oommen.org](mailto:devin@oommen.org)

## Selected projects

### [Legislative Bill Stats](https://github.com/Doommen3/congress-bill-stats)

How many bills does each legislator sponsor, and how many become law? I built a FastAPI dashboard for Congress and the Illinois General Assembly. I checked **10,089 Illinois bills** by reconstructing sponsor lists from legislative actions. The lists differed from the official summaries in **39 cases**, including corrections that never appeared in the action log.

[Explore the dashboard](https://congress-bill-stats.onrender.com/) · [Inspect the sponsor checks](https://github.com/Doommen3/congress-bill-stats/blob/main/backend/scripts/reconcile_il_sponsors.py)

### [Follow the Money IL](https://github.com/Doommen3/Illinois_campaign_finance)

I built a Flask app to search **6.4 million itemized receipts** from Illinois campaign filings alongside federal election records. My PostgreSQL queries and regression tests prevent double counting when a committee repeats a contribution in an amended report.

[Case study · When a $500 donation counts twice](https://github.com/Doommen3/Doommen3/blob/main/filing-amendments.md) · [Bulk import code](https://github.com/Doommen3/Illinois_campaign_finance/blob/main/database/bulk_download_loader.py)

### [Rural electrification in India](https://huskiecommons.lib.niu.edu/studentengagement-honorscapstones/1536/)

For my honors capstone in political science at Northern Illinois University, I merged 12 datasets covering **484,630 villages**. Using logistic and linear regression in R, I studied which villages had electricity and found that domestic access was associated with higher estimated consumption per person.

[R models and Quarto source](https://github.com/Doommen3/data_science_portfolio/blob/main/Consequences%20and%20Determinants%20of%20Electrification%20in%20India/Independentstudy_honorsproject/indep.study_finalpaper.qmd)

### [NIU crime map](https://github.com/Doommen3/Crimelogreader)

As news editor at the *Northern Star*, I wanted readers to see where campus police reported incidents. I extracted records from **250 PDFs** with Python, geocoded the locations and published an interactive map with R Shiny and Leaflet.

[Read the story and try the map](https://northernstar.info/121584/news/northern-star-launches-niu-pd-crime-map/) · [PDF parser](https://github.com/Doommen3/Crimelogreader/blob/main/pdf_parser.py) · [Map code](https://github.com/Doommen3/Crimelogreader/blob/main/app.R)

## Applied machine learning

*Selected work from private repositories*

- **Turnout and field planning.** I modeled turnout for **nearly 100,000 voters** with LightGBM, calibrated the probabilities with isotonic regression and checked performance across precincts. I used street networks and OR-Tools to plan walking routes for 191 canvassing areas.
- **Fitness app for iPhone and Apple Watch.** I’m building a SwiftUI app with offline workout logging and Bayesian strength estimates. I test predictions against later workouts and withhold personalized estimates when there’s too little history. The app is in private beta through TestFlight.

## More code

[Live transcription with Whisper and FastAPI](https://github.com/Doommen3/police_scanner_transcription) · [Local news coverage with DuckDB](https://github.com/Doommen3/il-news-cadence) · [Research archive](https://github.com/Doommen3/data_science_portfolio)
