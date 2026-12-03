# What gets read on Habr

Course project for "Automatic Data Collection with Python". I wanted to check something I'd been assuming for a while: that machine learning articles on Habr get more attention than plain Python ones. They don't.

## Data

Scraped with Selenium (headless Chrome) on 9 July 2026: site search for four queries (python, javascript, machine learning, cybersecurity), sorted by date, then every article page opened one by one. 674 pages collected, 501 left after cleaning: news items dropped, articles younger than 7 days dropped because their counters haven't settled yet. Column descriptions are in [DATA.md](DATA.md).

A couple of things that took more time than expected:
- Habr's search ignores the first Enter until the page's JS has hydrated, so the query needs a pause and a retry.
- The rating element doesn't render on about a quarter of pages, so rating is missing for 141 articles and I didn't use it as the main metric. Views per day is the main one.

## What came out

- Python articles get about 5 times more views per day than ML articles, so my starting hypothesis was wrong.
- Longer articles don't get more views, but they do get bookmarked more. People save long reads for later.
- Articles marked "Easy" are read less than Medium and Hard ones.

![views by topic](figures/views_by_topic.png)

## Files

- `Data_collection.ipynb` - scraping
- `Data_preparation_and_analysis.ipynb` - cleaning, features, analysis, charts
- `raw_data.csv` / `preprocessed_data.csv` - data before and after cleaning
- `presentation.pdf` - slides

Python, Selenium, pandas, matplotlib, seaborn.
