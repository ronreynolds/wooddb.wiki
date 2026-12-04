hello! :slightly_smiling_face:

## purpose(s)
the purposes of this project are:
- extract all the good data at [wood-database.com](https://wood-database.com) and put it into a local DB that i can then query and update as i like.
- create an ETL pipeline so that data can be normalized into relational tables
- create Web-UI pages to support searching and editing those normalized records
- possibly create a stand-alone mobile app with embedded DB so i can search for wood info offline (i.e., while in Rockler or at a wood dealer)
- get better at IDing wood species by their macroscopic features

## status
- 2026-12-03
  - finished
    - gathered all the wood-specific pages from the [wood-database](https://www.wood-database.com/)
      - i also downloaded the main images (but still need to work on a PHP to serve them up from local server)
      - i also downloaded the wood pages from the [hobbit-house](http://hobbithouseinc.com/personal/woodpics/) but have yet to work out how to parse them into useful data (they're rather free-form)
    - extracted pretty much all the data from those pages into  [combined-wood-data.yaml](../tree/main/combined-wood-data.yaml)
    - created some [PHP scripts](../tree/main/web) to display the list and details pulled from the database
  - in-progress
    - working on the [normalized data tables](../tree/main/sql) and their [mermade ERD](../tree/main/docs/wood-db-schema.md)
  - planned
    - the ETL pipeline [code](../tree/main/src/main/java/com/ronreynolds/wooddb/n) to populate the normalized tables from the raw data (with a bit of cleanup and cooking)
    - also need to create PHP to support adding new wood species records and editing existing records
    - looking at InsideWood DB pages