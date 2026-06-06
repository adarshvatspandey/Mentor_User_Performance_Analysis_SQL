# 🚀 SQL Mentor User Performance Analysis

## 📌 Project Overview

This project analyzes user submission data from a coding mentor platform using PostgreSQL. The objective is to evaluate user performance, identify top performers, measure user engagement, and generate daily and weekly leaderboards.
![image](https://github.com/adarshvatspandey/Mentor_User_Performance_Analysis_SQL/blob/3cd97a8a3b35c04ac506f95532e90f5748a624ec/Datasets.png)

The dataset contains information about users, questions attempted, points earned, and submission timestamps.

---

## 🛠 Technologies Used

* PostgreSQL
* SQL
* CSV Dataset
* GitHub

---

## 📂 Database Schema

### Table: user_submissions

| Column       | Data Type                |
| ------------ | ------------------------ |
| id           | SERIAL PRIMARY KEY       |
| user_id      | BIGINT                   |
| question_id  | INT                      |
| points       | INT                      |
| submitted_at | TIMESTAMP WITH TIME ZONE |
| username     | VARCHAR(50)              |

### Create Table

```sql
CREATE TABLE user_submissions (
    id SERIAL PRIMARY KEY,
    user_id BIGINT,
    question_id INT,
    points INT,
    submitted_at TIMESTAMP WITH TIME ZONE,
    username VARCHAR(50)
);
```

### Import Dataset

```sql
COPY user_submissions
FROM 'D:\SQL Mentor User Performance Analysis\user_sub_sql_mentor06nov.csv'
DELIMITER ','
CSV HEADER;
```

---

# 📊 Business Questions & SQL Solutions

## Q1. List all distinct users and their stats

### Problem Statement

Return:

* Username
* Total Submissions
* Total Points Earned

### SQL Query

```sql
SELECT
    username,
    COUNT(id) AS total_submissions,
    SUM(points) AS points_earned
FROM user_submissions
GROUP BY username
ORDER BY total_submissions DESC;
```

### Insight

Identifies the most active users and their overall performance.

---

## Q2. Calculate the daily average points for each user

### Problem Statement

Calculate average points earned by each user on each day.

### SQL Query

```sql
SELECT
    TO_CHAR(submitted_at, 'DD-MM') AS day,
    username,
    AVG(points) AS daily_avg_points
FROM user_submissions
GROUP BY 1, 2
ORDER BY username;
```

### Insight

Measures user consistency and daily performance.

---

## Q3. Find the top 3 users with the most correct submissions for each day

### Problem Statement

Generate a daily leaderboard based on correct submissions.

### SQL Query

```sql
WITH daily_submissions AS
(
    SELECT
        TO_CHAR(submitted_at, 'DD-MM') AS daily,
        username,
        SUM(
            CASE
                WHEN points > 0 THEN 1
                ELSE 0
            END
        ) AS correct_submissions
    FROM user_submissions
    GROUP BY 1, 2
),
users_rank AS
(
    SELECT
        daily,
        username,
        correct_submissions,
        DENSE_RANK() OVER(
            PARTITION BY daily
            ORDER BY correct_submissions DESC
        ) AS rank
    FROM daily_submissions
)

SELECT
    daily,
    username,
    correct_submissions
FROM users_rank
WHERE rank <= 3;
```

### Insight

Identifies the top performers each day.

---

## Q4. Find the top 5 users with the highest number of incorrect submissions

### Problem Statement

Analyze users with the most incorrect attempts.

### SQL Query

```sql
SELECT
    username,

    SUM(
        CASE
            WHEN points < 0 THEN 1
            ELSE 0
        END
    ) AS incorrect_submissions,

    SUM(
        CASE
            WHEN points > 0 THEN 1
            ELSE 0
        END
    ) AS correct_submissions,

    SUM(
        CASE
            WHEN points < 0 THEN points
            ELSE 0
        END
    ) AS incorrect_submission_points,

    SUM(
        CASE
            WHEN points > 0 THEN points
            ELSE 0
        END
    ) AS correct_submission_points,

    SUM(points) AS total_points

FROM user_submissions
GROUP BY username
ORDER BY incorrect_submissions DESC
LIMIT 5;
```

### Insight

Highlights users who may need additional guidance or practice.

---

## Q5. Find the top 10 performers for each week

### Problem Statement

Generate weekly rankings based on total points earned.

### SQL Query

```sql
SELECT *
FROM
(
    SELECT
        EXTRACT(WEEK FROM submitted_at) AS week_no,
        username,
        SUM(points) AS total_points_earned,

        DENSE_RANK() OVER(
            PARTITION BY EXTRACT(WEEK FROM submitted_at)
            ORDER BY SUM(points) DESC
        ) AS rank

    FROM user_submissions
    GROUP BY 1, 2
) AS weekly_rank

WHERE rank <= 10;
```

### Insight

Tracks top performers and engagement trends across weeks.

---

# 📈 SQL Concepts Used

### Aggregate Functions

```sql
COUNT()
SUM()
AVG()
```

### Conditional Aggregation

```sql
CASE WHEN
```

### Date Functions

```sql
TO_CHAR()
EXTRACT()
```

### Window Functions

```sql
DENSE_RANK()
```

### Common Table Expressions (CTEs)

```sql
WITH
```

### Grouping & Sorting

```sql
GROUP BY
ORDER BY
```

---

# 🎯 Key Findings

* Identified the most active users.
* Measured user consistency through daily average points.
* Generated daily leaderboards.
* Generated weekly leaderboards.
* Tracked incorrect submission behavior.
* Evaluated overall platform engagement and performance.

