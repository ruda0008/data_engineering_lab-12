# Discussion Questions (Answered)

## Q1. Same output what's the architectural difference?
- ETL transforms in the pipeline before writing. ELT writes raw first, then transforms inside the storage layer using SQL. ETL output = clean data at rest. ELT output = raw data + on-demand views.

## Q2. Why is preserving raw data in ELT valuable?
- Business requirements change. If you need to re-derive something you filtered out (like cancelled orders for chargeback analysis), ETL has already thrown it away. ELT keeps the source, you just write a new SQL query against orders_raw.

## Q3. How does the category summary mart show ELT's flexibility?
- The summary was built as a second SQL step against the same orders_raw table no changes to the ETL path, no re-running ingestion. ELT lets you build multiple derived views from one raw landing zone without touching what came before.

## Q4. 100 GB on a distributed cluster — ETL or ELT?
- ELT wins. Modern distributed engines (Spark, BigQuery, Snowflake) push transformation compute down to where the data lives. You avoid moving 100 GB through a transform layer before storage. ELT also allows query pushdown and columnar optimization that ETL pipelines external to the storage system can't leverage.

## Q5. Real-world scenario where you'd still prefer ETL:
- Sending data to a third-party system with a rigid schema and no SQL engine on the receiving end e.g., loading clean records into a legacy CRM via API, or sending structured data to an IoT device. The destination can't transform; it must receive clean data.