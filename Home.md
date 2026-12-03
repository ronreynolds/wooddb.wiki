hello! :slightly_smiling_face:

## purpose(s)
the purposes of this project are:
- to first extract all the good data at wood-database.com and put it into a local DB that i can then query and update as i like.
- to create an ETL pipeline so that data can be normalized into relational tables
- to create Web-UI pages to support searching and editing those normalized records
- to possibly create a stand-alone mobile app with embedded DB so i can search for wood info offline (i.e., while in Rockler or at a wood dealer)

## status
as of 2026-12-03 i've:
- gathered all the wood-specific pages from the [wood-database](https://www.wood-database.com/)
  - i also downloaded the main images (but still need to work on a PHP to serve them up from local server)
  - i also downloaded the wood pages from the [hobbit-house](http://hobbithouseinc.com/personal/woodpics/) but have yet to work out how to parse them into useful data (they're rather free-form)
- extracted pretty much all the data from those pages into a big YAML file [combined-wood-data.yaml](../blob/main/combined-wood-data.yaml)
- created some [PHP scripts](../tree/main/web) to display the list and details
- next step is to process the raw import data into [relational tables](../tree/main/sql) that will normalize and standardize the data a bit better.
  - what i'm currently calling ["normalizing"](../tree/main/src/main/java/com/ronreynolds/wooddb)
- also need to create PHP to support adding new wood species records and editing existing records