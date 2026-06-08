# MovieLens 100k Data Pipeline
## STQD6324 Data Management — Assignment 2

This project implements a data pipeline using **Apache Spark**, **Cassandra**, **HBase**, and **MongoDB** to analyse the MovieLens 100k dataset. The pipeline covers data ingestion from HDFS, RDD creation, DataFrame transformation, analytical queries using Spark SQL, and persistent storage across multiple NoSQL databases.

---

## Environment

| Component | Version |
|-----------|---------|
| Python | 2.7 |
| Apache Spark | 2.3.0 (HDP Sandbox) |
| Cassandra | 3.x |
| HBase | 2.x (HDP built-in) |
| MongoDB | 4.x |
| Zeppelin Notebook | 0.7.x |
| HDP Sandbox | 2.6.5 |

---

## Dataset

Download the MovieLens 100k dataset from [https://grouplens.org/datasets/movielens/100k/](https://grouplens.org/datasets/movielens/100k/)

Files used:
- `u.data` — 100,000 ratings from 943 users on 1,682 movies
- `u.user` — User demographic information (age, gender, occupation, zip)
- `u.item` — Movie information including title and 19 genre flags

---

## Repository Structure

```
Assignment2/
├── MovieLens_Assignment2.json    # Zeppelin Notebook
├── README.md                     # This file
└── screenshots/
    ├── hdfs_movielens_files.png
    ├── cassandra_tables_created.png
    ├── task1_avg_rating.png
    ├── task2_top10_movies.png
    ├── task3_user_fav_genre.png
    ├── task4_users_under20.png
    ├── task5_scientists.png
    ├── visualizations.png
    ├── cassandra_write_success.png
    ├── cassandra_read_validation.png
    ├── hbase_write_success.png
    ├── hbase_read_validation.png
    ├── mongodb_write_success.png
    └── mongodb_read_validation.png
```

---

## Setup Instructions

### 1. Start required services
```bash
sudo service cassandra start
# Start HBase and MongoDB via Ambari
```

### 2. Download and upload dataset to HDFS
```bash
cd /tmp
wget https://files.grouplens.org/datasets/movielens/ml-100k.zip
unzip ml-100k.zip
hdfs dfs -mkdir -p /movielens
hdfs dfs -put /tmp/ml-100k/u.data /movielens/
hdfs dfs -put /tmp/ml-100k/u.user /movielens/
hdfs dfs -put /tmp/ml-100k/u.item /movielens/
```

### 3. Create Cassandra keyspace and tables
```bash
cqlsh
```
```sql
CREATE KEYSPACE IF NOT EXISTS movielens
WITH replication = {'class': 'SimpleStrategy', 'replication_factor': 1};

USE movielens;

CREATE TABLE IF NOT EXISTS avg_ratings (
    item_id INT, title TEXT, avg_rating DOUBLE, num_ratings INT,
    PRIMARY KEY (item_id));

CREATE TABLE IF NOT EXISTS top10_movies (
    item_id INT, title TEXT, avg_rating DOUBLE, num_ratings INT,
    PRIMARY KEY (item_id));

CREATE TABLE IF NOT EXISTS user_fav_genre (
    user_id INT, genre TEXT, genre_count BIGINT,
    PRIMARY KEY (user_id));

CREATE TABLE IF NOT EXISTS users_under20 (
    user_id INT, age INT, gender TEXT, occupation TEXT,
    PRIMARY KEY (user_id));

CREATE TABLE IF NOT EXISTS scientists (
    user_id INT, age INT, gender TEXT, occupation TEXT,
    PRIMARY KEY (user_id));
```

### 4. Add Spark-Cassandra connector
```bash
wget https://repo1.maven.org/maven2/com/datastax/spark/spark-cassandra-connector_2.11/2.3.0/spark-cassandra-connector_2.11-2.3.0.jar -P /tmp/
wget https://repo1.maven.org/maven2/com/twitter/jsr166e/1.1.0/jsr166e-1.1.0.jar -P /tmp/
```

In Zeppelin interpreter settings, add:
```
spark.jars = /tmp/spark-cassandra-connector_2.11-2.3.0.jar,/tmp/jsr166e-1.1.0.jar
```

### 5. Open Zeppelin and import notebook
Go to `http://localhost:9995`, import `MovieLens_Assignment2.json`, and run all paragraphs.

---

## Analytical Tasks

| Task | Description |
|------|-------------|
| i | Calculate the average rating for each movie |
| ii | Identify the top 10 movies with the highest average ratings |
| iii | Identify users who rated ≥ 50 movies and their favourite genre |
| iv | Find all users who are less than 20 years old |
| v | Find all users whose occupation is scientist and age is between 30 and 40 |

---

## Key Findings

- **Top movie**: A Close Shave (1995) with average rating 4.49
- **Favourite genre**: Drama (64.3% of active users)
- **Users under 20**: 83 users, mostly aged 18-19
- **Scientists aged 30-40**: 16 users, predominantly male
