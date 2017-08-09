The sql directory of the db-tools repository contains scripts that are used throughout the entire pipeline. Some scripts are meant to be run manually on the [[SQL Processor tool|https://github.com/SeaAroundUs/db-tools/wiki/SQL-Processor]]. The rest have been built into the system, and will be run automatically.

### sql/aggregate_

- Refer to the [[Aggregate tool|https://github.com/SeaAroundUs/db-tools/wiki/Aggregate]]

### sql/insert_recon_catch_from_raw_catch.sql

- Prior to the raw data being ingested into Merlin, we insert information into the recon.catch table-- a simplified table that organizes most of the information by ID only. An important note about this script is that it implements the substitute feature based on the distribution.taxon_distribution_substitute table.

  - This script is used in step 3 of [[Stage 1: Preparing the recon.Catch table for export to the Allocation process|https://github.com/SeaAroundUs/lore/wiki/How-to-perform-an-Allocation-run#stage-1-preparing-the-reconcatch-table-for-export-to-the-allocation-process]]