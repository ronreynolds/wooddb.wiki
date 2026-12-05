# Extract Transform Load (ETL) Pipeline

The ETL pipeline is a process that extracts data from various sources, transforms it into a suitable format, and loads it into a target database or data warehouse. 
This pipeline is essential for integrating data from multiple sources, ensuring data consistency (if not quality), and making it available for searching and viewing.

## ETL Database
the ETL database should probably be separate from the normalized database because the ETL tables are only used once (or rarely) to ingest new data.  
it seems sloppy to leave them lying around cluttering the (hopefully cleaner and more normalized) wood-species database.
since MariaDB doesn't support namespaces (and perhaps because it's best to do it this way) it make sense to create a separate `wood_etl_db` to store ETL-specific tables to which no
normalized `wood_db` table refers.  :thinking:

`still working on how to diagram this with Mermaid; ideally it would be a flowchart + ERD but that doesn't seem to be possible` 
## Normalized Database
the `wood_db` is intended as the tidy place for searches and viewing to be directed; HOW that data has been populated, and from what raw uncooked data it was derived, shouldn't be kept
laying around after the ETL pipeline has ingested and transformed it into the normalized data going forward.  at least that's what i'm telling myself today. :)
