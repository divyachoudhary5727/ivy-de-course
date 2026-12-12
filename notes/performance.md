# Performance notes

Format: Session | What I saw | What I changed | What happened

## S1 – Storage and Delta
- S1-E5 | orders.csv was 907 KB | Wrote it as Parquet | 280.68 KB (287,420 bytes), about 69% smaller
- S1-E4 | stores_bronze had 26 rows, version 0 | Appended the same DataFrame again | 52 rows, 2 versions in DESCRIBE HISTORY; VERSION AS OF 0 still returned 26 rows

## S2 – Modelling
- S2-E6 | "Delivered revenue by category" on the star schema needed 1 join | Split category into dim_category + dim_product_sf (snowflake) | Same totals, but 2 joins, so more join work for no extra insight here
- S2-E4 | Weekend vs weekday revenue per day | Joined fact to dim_date | Weekend 236,109 vs weekday 189,215 per day (+46,894)

## S3 – Spark execution
- S3-E3 | Revenue by city + orderBy showed 3 Exchange operators | Read explain("formatted") and mapped each one: join (SinglePartition), groupBy (hashpartitioning), orderBy (rangepartitioning) | Each wide step = 1 shuffle; [need to investigate some changes]
- S3-E4 | order_items.csv read as 2 partitions (44,876 and 5,125 rows) | Set spark.sql.files.maxPartitionBytes to 256 KB | 5 partitions; setting reset afterwards
- S3-E5 | Category revenue join: Scan of order_items.csv read the most rows | Opened the query profile | Top category Staples (1,726,838); time : 353ms and
  rows scanned : 49.81K
- S3-E6 | collect() on sales_10_years caused driver OOM | Replaced with SELECT SUM(revenue) in SQL | Aggregation runs on the cluster, only 1 row returns to the driver
