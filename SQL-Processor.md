# Usage

The SQL Processor tool allows its user to execute scripts found in the [sql directory](https://github.com/SeaAroundUs/db-tools/tree/master/sql).

# Setup

* Please ensure that you have python and that all of its packages have been [installed properly](https://github.com/SeaAroundUs/lore/wiki/Python). To ensure that your packages are present and updated, run `pip install -r requirements.txt` in the parent directory.

* In the Command Prompt (CMD), change directory (cd) to the top directory of the db-tools repo: ```cd <db-tools directory>```

* Run: ```python sqlprocessor_gui.py```

* Enter the [credentials](https://github.com/SeaAroundUs/db-tools/wiki/DB-Connection) for the QA or production server and then press the Test Connection button.

# db_sqlfile

### sql/refresh_matviews.sql

- If during development any tables in the db are modified, we need to refresh the materialized views to pick up any changes. This script refreshes all schemas and their corresponding matviews.

  - Materialized views are nothing more than views written as SQL queries to join data from one or more tables in the db. The difference between materialized views and a regular view is that the query is only run when you either first create the materialized view or when you refresh the view. In between refresh, the data is actually stored on disk.

  - We have a web UI that uses complex data. If we use a regular view, the web UI request will have to run query hitting many tables via complex joins on the fly. We put materialized views in place, because those complex queries will have been rendered into web-ready form already and stored in the materialized views.

### sql/refresh_web_mv.sql

- If during development any tables in the db are modified, we need to refresh the materialized views to pick up any changes. This script refreshes all the web, geo and allocation schemas and their corresponding matviews.

### sql/refresh_validation_result.sql

* Refreshes validation rules on http://qa1.recon.seaaroundus.org/data_ingest/health/

  - To modify which validation rules are run by the db-tool, open the sql\refresh_validation_result.sql file in the db-tools repo and add/change the where clause to the code. Do **not** check these changes into GIT.

  - For reference, you can view the recon.validation_rule table: 

```sql
select * from validation_rule order by 1;
```