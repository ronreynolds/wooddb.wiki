hello! :slightly_smiling_face:

## purpose(s)
the purposes of this project are:
- extract all the good data at [wood-database.com](https://wood-database.com) and put it into a local DB that i can then query and update as i like.
- create an ETL pipeline so that data can be normalized into relational tables
- create Web-UI pages to support searching and editing those normalized records
- possibly create a stand-alone mobile app with embedded DB so i can search for wood info offline (i.e., while in Rockler or at a wood dealer)
- get better at IDing wood species by their macroscopic features

## status
- 2026-12-05
  - **finished**
    - gathering all modern hardwood and softwood data from [InsideWood](https://insidewood.lib.ncsu.edu/)
      - stored as 4 local tsv files; might check them in
  - **in-progress**
    - creating schema and code to populate it containing all the InsideWood data (up to 9,056 trees; duplicates TBD)
    - still working on cleaning up ERDs of wood-database data; need to consider how to merge in InsideWood data into the same tables (somewhat)
      - inside-wood data is fine-grained but proseless so likely i'll create super-set normalized tables to combine both
  - **planned**
    - create PHPs to view the InsideWood data; also need to restructure things so wood-database data isn't the defacto data source (as it has been so far)
    - might move ETL tables out of the wood-db; especially if cross-db links are as easy as they sound in MariaDB (and since it lacks namespaces and i don't want ugly long table names if i can help it)
    - still need to design/create the TLS pipeline to move wood-database (and inside-wood) data into the normalized tables
    - and still need to create pages to view and then edit the normalized wood species records
    - and thinking this outline format isn't going to scale well...; perhaps a Smartsheet project plan... :thinking:
- 2026-12-03
  - **finished**
    - gathered all the wood-specific pages from the [wood-database](https://www.wood-database.com/)
      - i also downloaded the main images (but still need to work on a PHP to serve them up from local server)
      - i also downloaded the wood pages from the [hobbit-house](http://hobbithouseinc.com/personal/woodpics/) but have yet to work out how to parse them into useful data (they're rather free-form)
    - extracted pretty much all the data from those pages into  [combined-wood-data.yaml](../tree/main/combined-wood-data.yaml)
    - created some [PHP scripts](../tree/main/web) to display the list and details pulled from the database
  - **in-progress**
    - working on the [normalized data tables](../tree/main/sql) and their [mermaid ERD](../tree/main/docs/wood-db-schema.md)
  - **planned**
    - the ETL pipeline [code](../tree/main/src/main/java/com/ronreynolds/wooddb/n) to populate the normalized tables from the raw data (with a bit of cleanup and cooking)
    - also need to create PHP to support adding new wood species records and editing existing records
    - looking at InsideWood DB pages