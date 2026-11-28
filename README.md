# Retail Data Warehouse: Near-Real-Time ETL with MESHJOIN

![Python](https://img.shields.io/badge/Python-3.10-blue) ![MySQL](https://img.shields.io/badge/MySQL-8.0-orange) ![ETL](https://img.shields.io/badge/ETL-streaming-green)

A data warehouse for a retail chain that loads **online sales in near real time** and **store sales every hour**. Each sale is enriched with customer and product details using the **MESHJOIN** stream-relation join, loaded into a **MySQL star schema**, and analysed with **20 OLAP queries**.

<!-- Demo GIF goes here -->

## The problem

Online sales arrive as a continuous stream and must reach the warehouse within seconds. Store sales arrive in hourly batches. Each sale only contains IDs (customer, product), but analysis needs details such as gender, age group, product category and supplier, which live in Master Data that is too large to keep in memory.

Looking up the Master Data once per sale causes too many random disk reads to keep up with the stream. Waiting for all the data and running one big join is not near real time. **MESHJOIN** solves this by reading the Master Data in partitions, in a loop, and joining each partition with many stream tuples at once.

## Architecture

```mermaid
flowchart TD
    A[Online Retail.xlsx<br/>541,909 rows] --> B[dataprep.py<br/>clean, MD5 split, Master Data]
    B --> C[Online stream CSV<br/>278,740 rows]
    B --> D[(periodic_sales_data<br/>119,144 rows, 48 groups)]
    B --> M[(customer_md / product_md<br/>Master Data on disk)]
    C --> E[OnlineThread<br/>80/s peak, 10/s non-peak]
    D --> F[PeriodicThread<br/>1 group per simulated hour]
    E --> G[Stream buffer<br/>max 1,000]
    F --> G
    F -. peak overflow .-> S[(shed_table)]
    S -. non-peak recovery .-> G
    G --> H[MeshJoinThread<br/>MESHJOIN]
    M -- 500-row partitions --> H
    H --> L[loader.py<br/>revenue, dimensions]
    L --> W[(Star schema<br/>fact_sales + 5 dimensions)]
    W --> Q[20 OLAP queries]
```

## Features

- **MESHJOIN** with a stream buffer, a multi-map hash table, a queue of chunks and a disk buffer; Master Data is read 500 rows at a time and never fully loaded into memory
- **Two Master Data passes** (customer and product) in the same iteration
- **Three threads**: online stream, hourly periodic loader, and the join itself
- **Priority**: online first, then periodic, then shed transactions
- **Load shedding**: in peak time, periodic transactions that do not fit are written to disk and processed later in non-peak time; online transactions are never shed
- **Runtime commands**: switch peak/non-peak, change speeds, pause either stream, view live status
- **Star schema** with surrogate keys and a time dimension (hour, month, quarter, season, half-year, weekday/weekend)
- **20 OLAP queries** using window functions (`RANK`, `LAG`), `ROLLUP`, conditional aggregation and a view

## Results

| Metric | Value |
|---|---|
| Raw transactions | 541,909 |
| After cleaning | 397,884 |
| Online / periodic split | 70.06% / 29.94% |
| Customers / products | 4,338 / 3,665 |
| Master Data partitions | 9 (customer), 8 (product) |
| Loaded into the warehouse | **397,884** (no loss, no duplicates) |
| Example shedding run | 3,965 shed in peak, all 3,965 recovered in non-peak |

## Design decisions

- **Online sales always have room.** The stream buffer holds 1,000 transactions, but periodic (store) sales may use at most 500 of those slots. A store group of about 2,482 sales arrives all at once, and without this limit it could fill the whole buffer and block the online stream, which is the top priority.
- **The hash table is a multi-map.** One customer can have many sales in memory at the same time. With a normal hash table, each new sale would overwrite the previous one for that customer. A multi-map keeps a list of sales per key, and a hash table lets each Master Data row find its matching sales instantly instead of scanning every sale in memory.
- **A chunk stays for 9 iterations.** The customer Master Data has 9 partitions and the product Master Data has 8, so a chunk must stay for max(9, 8) = 9 iterations to be compared with every partition of both tables. If it left earlier, sales whose customer is in a partition it had not seen yet would never be matched.
- **Shed transactions go to disk, not memory.** Memory is limited and is needed for the online stream. During peak time, the periodic transactions that do not fit are written to a table on disk, which has plenty of space and survives a crash. In non-peak time they are read back and processed, so nothing is lost.
- **Star schema instead of snowflake.** Every dimension joins directly to the fact table, so queries need fewer joins and run faster. A snowflake schema splits dimensions into sub-tables (for example, category or supplier under product), which saves space but adds joins. Both have their uses, but the main goal here was simple, fast analytical queries.

## What I learned

- The hardest part was understanding MESHJOIN. Working through it with simple analogies and AI-assisted explanations helped me understand how it works internally, from the hash table to the queue to the cyclic reading of partitions.
- I learned how a near-real-time data warehouse manages different streams of data, loading and joining them at the same time while making sure no data is lost or corrupted.
- Next time, I would like to move this closer to a true real-time warehouse, and try HYBRIDJOIN, which uses an index to load only the partition that is needed instead of reading every partition in turn.
## Tech stack

Python (pandas, mysql-connector, threading), MySQL 8, MySQL Workbench

## How to run

```bash
pip install pandas openpyxl mysql-connector-python
```

1. Run `Create-DW/retail_dw.sql` in MySQL Workbench.
2. Download the dataset (link below) into `Data/`, then run `python Mesh-Join/dataprep.py`.
3. Start the pipeline: `python Mesh-Join/main.py`
4. While it runs, type `status`, `peak`, `non-peak`, `set-peak 200` or `quit`.
5. Run `Queries-DW/Queries.sql` in Workbench.

Full step-by-step instructions are in [`ReadMe/ReadMe.md`](ReadMe/ReadMe.md).

## Project structure

```
Create-DW/        star schema and working tables
Mesh-Join/        dataprep.py, meshjoin.py, main.py, loader.py
Queries-DW/       20 OLAP queries and the view
Data/             Master Data, online stream, data note
ReadMe/           full run instructions
```

## Dataset

Chen, D., Sain, S. L., and Guo, K. *Online Retail*. UCI Machine Learning Repository. https://archive.ics.uci.edu/dataset/352/online+retail

## Author

**Haziq Mubashir**, Data Science, FAST NUCES Islamabad
Course project for Data Warehousing & Business Intelligence (Fall 2026), graded 93/100.