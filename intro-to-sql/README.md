# Intro to SQL — Google BigQuery

![Course](https://img.shields.io/badge/Kaggle-Intro%20to%20SQL-20BEFF) ![Status](https://img.shields.io/badge/Status-Complete-brightgreen)

**Course:** [Kaggle — Intro to SQL](https://www.kaggle.com/learn/intro-to-sql)
**Tools:** Python, Google BigQuery, `google-cloud-bigquery`

## Overview

Fundamentals of querying large-scale datasets using SQL on Google BigQuery, Google Cloud's serverless data warehouse. Each lesson works with a different real public dataset, forcing a fresh schema to be understood before writing any query.

## Lesson Summary

| # | Lesson | Dataset | Core Concept |
|---|---|---|---|
| 1 | Getting Started With SQL and BigQuery | Chicago Crime | Client, Dataset/Table refs, schema inspection |
| 2 | Select, From & Where | OpenAQ (air quality) | Row-level filtering |
| 3 | Group By, Having & Count | Hacker News | Aggregation + post-aggregation filtering |
| 4 | Order By | World Bank Education | Ranking aggregated results |
| 5 | As & With | Chicago Taxi Trips | CTEs for scoped, efficient querying |
| 6 | Joining Data | Stack Overflow | Combining tables via shared keys |

---

## Lesson 1 — Getting Started With SQL and BigQuery

**Dataset:** Chicago Crime

Connected to BigQuery via a `Client` object, explored a dataset's tables, and read a table's schema to check column types before trusting any assumption about the data.

```python
client = bigquery.Client()
dataset_ref = client.dataset("chicago_crime", project="bigquery-public-data")
dataset = client.get_dataset(dataset_ref)

tables = list(client.list_tables(dataset))
num_tables = len(tables)

table_ref = dataset_ref.table("crime")
table = client.get_table(table_ref)
num_timestamp_fields = sum(1 for field in table.schema if field.field_type == "TIMESTAMP")
```

**Takeaway:** always inspect a table's schema before writing queries against it — column types and names aren't guaranteed to match assumptions.

## Lesson 2 — Select, From & Where

**Dataset:** OpenAQ (global air quality)

```python
first_query = """
              SELECT country
              FROM `bigquery-public-data.openaq.global_air_quality`
              WHERE unit = 'ppm'
              """

zero_pollution_query = """
                        SELECT *
                        FROM `bigquery-public-data.openaq.global_air_quality`
                        WHERE value = 0
                        """
```

**Takeaway:** `WHERE` filters raw rows before any aggregation happens.

## Lesson 3 — Group By, Having & Count

**Dataset:** Hacker News

```python
prolific_commenters_query = """
                             SELECT `by`, COUNT(1) AS NumPosts
                             FROM `bigquery-public-data.hacker_news.full`
                             GROUP BY `by`
                             HAVING COUNT(1) > 10000
                             """
```

**Takeaway:** `HAVING` filters on aggregated results (post-GROUP BY), which `WHERE` cannot do. Also: never assume column names — the author column here was `by`, not `author`, and needed backticks since `BY` is a SQL keyword.

## Lesson 4 — Order By

**Dataset:** World Bank International Education

```python
country_spend_pct_query = """
                          SELECT country_name, AVG(value) AS avg_ed_spending_pct
                          FROM `bigquery-public-data.world_bank_intl_education.international_education`
                          WHERE indicator_code = 'SE.XPD.TOTL.GD.ZS' AND year >= 2010 AND year <= 2017
                          GROUP BY country_name
                          ORDER BY avg_ed_spending_pct DESC
                          """
```

**Takeaway:** `ORDER BY` combined with `GROUP BY`/`HAVING` turns raw aggregation into a ranked, decision-ready result.

## Lesson 5 — As & With

**Dataset:** Chicago Taxi Trips

```python
speeds_query = """
               WITH RelevantRides AS
               (
                   SELECT EXTRACT(HOUR FROM trip_start_timestamp) AS hour_of_day, 
                          trip_miles, trip_seconds
                   FROM `bigquery-public-data.chicago_taxi_trips.taxi_trips`
                   WHERE trip_start_timestamp > '2016-01-01' AND trip_start_timestamp < '2016-04-01'
                         AND trip_seconds > 0 AND trip_miles > 0
               )
               SELECT hour_of_day, COUNT(1) AS num_trips,
                      3600 * SUM(trip_miles) / SUM(trip_seconds) AS avg_mph
               FROM RelevantRides
               GROUP BY hour_of_day
               ORDER BY hour_of_day
               """
```

**Takeaway:** a CTE (`WITH`) pre-filters to only the needed columns/rows before the real aggregation runs — critical for controlling how much of a huge table gets scanned.

## Lesson 6 — Joining Data

**Dataset:** Stack Overflow

```python
bigquery_experts_query = """
                         SELECT a.owner_user_id AS user_id, COUNT(1) AS number_of_answers
                         FROM `bigquery-public-data.stackoverflow.posts_questions` AS q
                         INNER JOIN `bigquery-public-data.stackoverflow.posts_answers` AS a
                             ON q.id = a.parent_id
                         WHERE q.tags LIKE '%bigquery%'
                         GROUP BY a.owner_user_id
                         """
```

**Takeaway:** a JOIN is fundamentally one question — which column actually connects these two tables.

## Certificate

![Certificate](./certificate.png)
