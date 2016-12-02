# Setup

* In the Command Prompt (CMD), change directory (cd) to the top directory of the db-tools repo: ```cd <db-tools directory>```

* Run: ```python sqlprocessor_gui.py```

* Enter the [credentials](https://github.com/SeaAroundUs/db-tools/wiki/DB-Connection) for the QA or production server and then press the Test Connection button.

# db_sqlfile

### sql/refresh_validation_result.sql

* Refreshes validation rules on http://qa1.recon.seaaroundus.org/data_ingest/health/

  - To modify which validation rules are run by the db-tool, open the sql\refresh_validation_result.sql file in the db-tools repo and add/change the where clause to the code. Do **not** check these changes into GIT.

  - For reference, you can view the recon.validation_rule table: 

```sql
select * from validation_rule order by 1;
```