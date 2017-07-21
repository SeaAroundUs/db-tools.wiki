# Usage

The Pull Data tab permits the transfer of data from the Source DB to the Main DB. The Main DB is your database instance whereas the source DB is where you pull data from.

# Setup

- Please ensure that you have python and that all of its packages have been [installed properly](https://github.com/SeaAroundUs/lore/wiki/Python). To ensure that your packages are present and updated, run `pip install -r requirements.txt` in the parent directory.

- For viable connection settings, see [DB Connection](https://github.com/SeaAroundUs/db-tools/wiki/DB-Connection).

- For more detail on where in the allocation release pipeline that this tool is used, please refer to the [Populate Web QA page](https://github.com/SeaAroundUs/lore/wiki/Populate-Web-QA-DB-with-Merlin-Allocation-&-Prodution-Integration-DB-tables).

- The pull tool is separated into two GUIs, so you can opt to use the data_pump which consolidates them: run: `python data_pump.py`

## Integration DB Tables to Pull

Navigate to your db-tools directory and run: `python pull_integration_data.py`

| Source           | Main              |
|:-----------------|:------------------|
| sau_int          | sau               |
| sau_geo          | sau               |
| sau_geo          | sau_int           |
| sau_int          | merlin (postgres) |
| sau_int, sau_geo | local             |

---
### Note that the pull does not support sau_int to sau_int transfers. There is a Jenkins build that is used to pull Prod Integration DB data down to the QA Integration DB instance.
---

1) To get a list of the integration tables that can be pulled, click on the red button "Get list of integration tables to pull data down."

- To modify this list, edit the populate_admin.sql files in the [integration-database](https://github.com/SeaAroundUs/integration-database/blob/master/populate_admin.sql) and in the [web-database](https://github.com/SeaAroundUs/web-database/blob/master/populate_admin.sql) and their corresponding admin.datatransfer_tables.

2) Before proceeding with the complete copy, care is taken to assure that foreign keys are **first** disassociated from the tables. This is because a table cannot be truncated if it is the parent table in a foreign key relationship with other table(s) in the schema. Do this by using the red button "Drop foreign keys." Note that the drop foreign key operation is effected on the target db ("Main DB") and creates a copy of the foreign keys in the table "admin.database_foreign_key" (in the admin schema). **These saved foreign keys are then restored to the target db afterwards.**

3) Once the foreign keys have been successfully dropped, click on "Pull all integration tables." 

4) Next, the foreign keys have to be restored by using the red button "Restore foreign keys." the copy.

5) Lastly, press the red button "Refresh all materialized views" updates the target physical data that is dependent on the source tables. Materialized views are updated when the "Pull all allocation" or "Pull all integrated" buttons are selected. However, in cases where only one or two tables are updated, then the refresh procedure has to be called to assure that physical data in views are updated. Note that the refresh procedure may slow the system down, considerably if many tables are being updated. Thus, care needs to be taken when opting to refresh.

---
### Remember, always execute the pull step for the GUI in this order: DROP -> PULL -> RESTORE
---

## Allocation DB Tables to Pull

Navigate to your db-tools directory and run: `python pull_allocation_data.py`

| Source        | Main              |
|:------------- |:------------------|
| merlin (SQL)  | sau               |

Refer to the steps taken in "Integration DB Tables to Pull" as they are essentially the same. Note, that you will instead click on the red button "Get list of allocation tables to pull data down."

- To modify this list, edit the populate_admin.sql files in the [web-database](https://github.com/SeaAroundUs/web-database/blob/master/populate_admin.sql) and their corresponding admin.datatransfer_tables.

## Merlin (postgres)

- Refer to the [merlin-database](https://github.com/SeaAroundUs/merlin-database/blob/master/populate_admin.sql)
- Note that this pull feature is the same code that currently pulls 'sqlserver merlin' data down to the sau (web) database.

