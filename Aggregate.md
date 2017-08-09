# Usage

The five aggregate scripts are run one after another when running the [[aggregate tool|https://github.com/SeaAroundUs/db-tools/blob/0a2c2756ed9b9c3b42004a85ef10b9228158124e/aggregate.py]] for step 14 of [[populating Web QA|https://github.com/SeaAroundUs/lore/wiki/Populate-Web-QA-DB-with-Merlin-Allocation-&-Prodution-Integration-DB-tables]]. Each aggregate step compiles data by region and then populates the web.v_fact_data table. Note that this tool drops and re-creates indexes during the aggregation process. 

The following scripts are used during this process:

```
sql/aggregate_eez.sql
sql/aggregate_high_seas.sql
sql/aggregate_lme.sql
sql/aggregate_rfmo.sql
sql/aggregate_global.sql
```

The following marine layers are assigned:

| Region    | Marine Layer ID |
| :-------: | :-------------: |
| EEZ       | 1               |
| High Seas | 2               |
| LME       | 3               |
| RFMO      | 4               |
| Global    | 6               |

# Setup

**Note that you are unlikely to run this module separately; instead, it will be used during the allocation process.** However, below summarizes the steps to start up the aggregate.py tool.

* Please ensure that you have python and that all of its packages have been [installed properly](https://github.com/SeaAroundUs/lore/wiki/Python). To ensure that your packages are present and updated, run `pip install -r requirements.txt` in the parent directory.

* In the Command Prompt (CMD), change directory (cd) to the top directory of the db-tools repo: `cd <db-tools directory>`

* Run: `python aggregate.py`

* Enter the [credentials](https://github.com/SeaAroundUs/db-tools/wiki/DB-Connection) for the QA or production server and then press the Test Connection button.