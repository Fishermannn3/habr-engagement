README for preprocessed_data.csv
=================================

Data source
-----------
habr.com (tech blogging platform), English interface.
Articles were found through the site search (https://habr.com/en/search/) for four
queries: "python", "javascript", "machine learning", "cybersecurity", sorted by date.
Collected with Selenium on 9 July 2026 (see Data_collection.ipynb).

Number of observations
----------------------
501 rows (out of 674 raw rows; see the filters below).

What one observation represents
-------------------------------
One row = one Habr article (an individual article page). For every article the row
stores its metadata and engagement counters at the moment of collection.
Raw scraped values (before cleaning and filtering) are in raw_data.csv; this file is
the cleaned version produced by Data_preparation_and_analysis.ipynb.

Columns
-------
url              (string)   - link to the article page the data was collected from
search_query     (string)   - which of the four search queries found this article
title            (string)   - article title (Russian or English)
author           (string)   - username of the author
published_at     (datetime) - publication date and time, ISO 8601, UTC
views            (float)    - number of views; Habr rounds large values ("12K" -> 12000)
rating           (float)    - article rating = upvotes minus downvotes (can be negative);
                              missing for 141 articles where the element did not render
bookmarks        (float)    - how many users bookmarked the article
comments         (float)    - number of comments
reading_time_min (float)    - estimated reading time in minutes (shown by Habr)
complexity       (string)   - difficulty label: Easy / Medium / Hard; empty if the
                              author did not set it (34 articles)
hubs             (string)   - list of hubs (site categories) joined with "; "
n_hubs           (int)      - number of hubs the article belongs to
n_words          (int)      - length of the article body in words
age_days         (float)    - article age in days at the moment of collection
views_per_day    (float)    - views / age_days, the main engagement measure
is_english       (bool)     - True if the title contains no Cyrillic characters
weekday          (string)   - day of week of publication (Monday, ...)

Filters applied (see the notebook for details)
----------------------------------------------
- dropped short news items (/news/ urls), only regular articles kept (-79 rows);
- dropped duplicate urls (0: duplicates already removed during collection);
- dropped rows where views / date / reading time failed to parse (0 such rows);
- dropped articles younger than 7 days, their counters are not stable yet (-94 rows).

Publication dates in the final sample: 22 Oct 2025 - 2 Jul 2026.
Encoding: UTF-8 with BOM (opens correctly in Excel).
