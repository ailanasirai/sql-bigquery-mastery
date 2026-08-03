# Advanced SQL — Google BigQuery

![Course](https://img.shields.io/badge/Kaggle-Advanced%20SQL-20BEFF) ![Status](https://img.shields.io/badge/Status-Complete-brightgreen)

**Course:** [Kaggle — Advanced SQL](https://www.kaggle.com/learn/advanced-sql)
**Tools:** Python, Google BigQuery, `google-cloud-bigquery`

## Overview

Builds on Intro to SQL by shifting focus from *writing* queries to *trusting* them — correct JOIN selection, window functions, nested/repeated data structures, and deciding which queries are actually worth optimizing in a production setting.

## Lesson Summary

| # | Lesson | Dataset | Core Concept |
|---|---|---|---|
| 1 | JOINs | Stack Overflow | INNER vs LEFT vs FULL JOIN, UNION |
| 2 | Analytic (Window) Functions | Chicago Taxi Trips | OVER, PARTITION BY, RANK, LAG |
| 3 | Nested and Repeated Data | GitHub Repos | Dot notation, UNNEST |
| 4 | Writing Efficient Queries | Hypothetical production systems | Prioritizing what to optimize |

---

### Lesson 1 — JOINs

| | |
|---|---|
| **Problem** | A query measuring "% of questions answered" on Stack Overflow returned an impossible 100% — a sign the query itself was flawed, not the data. |
| **Approach** | Diagnose that `INNER JOIN` silently drops rows with no match on either side — here, every unanswered question. Switch to `LEFT JOIN` to keep all questions, matched or not. |
| **Solution** | `LEFT JOIN` for the 2-table case; a 3-table `LEFT JOIN` (users → questions → answers) to track every user regardless of activity; `UNION DISTINCT` to safely combine and deduplicate user IDs across separate queries. |
| **Takeaway** | A query can run without error and still return a fundamentally wrong answer — the JOIN type determines what data survives, not just how results are displayed. |

```python
correct_query = """
                SELECT q.id AS q_id,
                    MIN(TIMESTAMP_DIFF(a.creation_date, q.creation_date, SECOND)) as time_to_answer
                FROM `bigquery-public-data.stackoverflow.posts_questions` AS q
                    LEFT JOIN `bigquery-public-data.stackoverflow.posts_answers` AS a
                ON q.id = a.parent_id
                WHERE q.creation_date >= '2018-01-01' and q.creation_date < '2018-02-01'
                GROUP BY q_id
                ORDER BY time_to_answer
                """
```

### Lesson 2 — Analytic (Window) Functions

| | |
|---|---|
| **Problem** | Build a 7-day rolling average of daily taxi trips; number each trip within its pickup zone; calculate the break time between a driver's consecutive trips. |
| **Approach** | Use `OVER()` windows instead of collapsing rows with `GROUP BY` — each row keeps its identity while gaining context from neighboring rows. |
| **Solution** | `AVG() OVER (ORDER BY ... ROWS BETWEEN 3 PRECEDING AND 3 FOLLOWING)`; `RANK() OVER (PARTITION BY ... ORDER BY ...)`; `LAG() OVER (PARTITION BY taxi_id ORDER BY trip_start_timestamp)`. |
| **Takeaway** | Window functions compute across a set of related rows without collapsing them — the first SQL concept that felt like programming rather than querying. |

```python
avg_num_trips_query = """
                      WITH trips_by_day AS
                      (
                        SELECT DATE(trip_start_timestamp) AS trip_date, COUNT(*) as num_trips
                        FROM `bigquery-public-data.chicago_taxi_trips.taxi_trips`
                        WHERE trip_start_timestamp > '2016-01-01' AND trip_start_timestamp < '2016-04-01'
                        GROUP BY trip_date
                      )
                      SELECT trip_date,
                          AVG(num_trips) OVER (
                              ORDER BY trip_date
                              ROWS BETWEEN 3 PRECEDING AND 3 FOLLOWING
                          ) AS avg_num_trips
                      FROM trips_by_day
                      """
```

### Lesson 3 — Nested and Repeated Data

| | |
|---|---|
| **Problem** | Find the most active GitHub committers of 2016; rank the most widely used programming languages across all public repos. |
| **Approach** | GitHub's dataset stores commit/language data as nested and repeated fields — a single row can hold an entire array of values. Access nested fields via dot notation; flatten repeated arrays with `UNNEST()` before grouping. |
| **Solution** | `committer.name`, `committer.date` (nested); `UNNEST(language) AS l` (repeated). |
| **Takeaway** | Repeated fields must be explicitly unpacked before they behave like normal rows — skipping this silently breaks any `GROUP BY` or `COUNT`. |

```python
max_commits_query = """
                    SELECT committer.name AS committer_name, COUNT(*) AS num_commits
                    FROM `bigquery-public-data.github_repos.sample_commits`
                    WHERE committer.date >= '2016-01-01' AND committer.date < '2017-01-01'
                    GROUP BY committer_name
                    ORDER BY num_commits DESC
                    """

pop_lang_query = """
                 SELECT l.name AS language_name, COUNT(*) AS num_repos
                 FROM `bigquery-public-data.github_repos.languages`, UNNEST(language) AS l
                 GROUP BY language_name
                 ORDER BY num_repos DESC
                 """
```

### Lesson 4 — Writing Efficient Queries

| | |
|---|---|
| **Problem** | Given three hypothetical production query scenarios and time to optimize only one, decide which one actually deserves it. |
| **Approach** | Optimization priority isn't about query complexity — it's about execution frequency and data growth. A live GPS-lookup query hit continuously on growing data outweighs a query run occasionally against a static table. |
| **Solution** | Identified the real-time, high-frequency query as the one worth optimizing. |
| **Takeaway** | Efficiency work is an engineering decision about *where* time is spent, not just a technical exercise in writing clever SQL. |

## Certificate

![Certificate](./certificate.png)
