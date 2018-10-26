# Usage

The Taxon Extent tool allows you to upload taxon extent shapefile polygons to the PROD database, roll-up taxon extents, simplify taxon extents, and extract taxon extents from the database.

# Setup

* Please ensure that you have python and that all of its packages have been [installed properly](https://github.com/SeaAroundUs/lore/wiki/Python). To ensure that your packages are present and updated, run `pip install -r requirements.txt` in the parent directory.

* In the Command Prompt (CMD), change directory (cd) to the top directory of the db-tools repo: `cd <db-tools directory>`

* Run: `python taxon_extent.py`

* Enter the [credentials](https://github.com/SeaAroundUs/db-tools/wiki/DB-Connection) for the QA or production server and then press the Test Connection button.

__Note:__ It may be handy to have a folder called "ERRORS with Uploads", outside of your upload directory, and move any problem files there immediately. This is a good step if you have a lot going on and may forget to fix and re-upload those files. 

# Uploading extents

1. Under 'Taxon Extent Shape Input Directory' it should read: `taxon_extent_upload`. Your taxon extent shapefiles should be copied to the `C:\..\..\db-tools\taxon_extent_upload` directory to upload a new taxon extent to the database. 

  - Remember the file convention: the name of the shapefile (and all associated GIS files) should be the taxon key, within a containing folder that is their taxon name. For example, if you were uploading an extent for the Great white shark, the `taxon_extent_upload` directory should contain a directory called `Carcharodon carcharias`, and within that directory should be `600751.shp`.

2. Once the extents are copied to the taxon extent upload directory, press the 'Load Into DB' button to load all the extents into the database. 

**Congrats!** You've uploaded your first extents to the database. Now get back to work and make some more!

## Common uploading errors

Once the program has finished running, you may receive some errors such as:
1. "Taxon key 002000 not found in master.taxon"

  - You most likely have either a typo either in your shapefile name or the taxon name in the shapefile containing folder. 

2. "Unable to get geom for feature 342512. Was skipped.:

  - There is an error with the shapefile itself. Check that you saved it as .shp; that the file is not corrupt; that the file is in fact a polygon and not a line or point.

3. "Input extent for 690324 has 2 features. Only one feature is expected."

  - This means that your shapefile has multiple features, as opposed to one feature with multiple parts. A good example of a multipart feature is [Hawaii](http://desktop.arcgis.com/en/arcmap/10.3/manage-data/creating-new-features/creating-a-multipart-line-or-a-multipart-polygon.htm): one feature (Hawaii), split up into multiple islands parts (Big Island, Maui, Oahu, etc.). Perhaps when you were adding a new area to your extent you accidentally selected "add feature" rather than "add part".

  - A quick way to check this: if you use the "Select features by area or single click" tool in QGIS and click a piece of your shapefile, does the whole thing become highlighted in yellow, or only one chunk? If only one chunk is highlighted, you have multiple features.  

  - To fix this, you may need to combine the multiple features together using the "Singleparts to Multipart" tool.

    - In QGIS 2.18: `Vector > Geometry tools > Singleparts to Multipart`.

# Taxon Rollup

The next thing you often have to do after uploading many (100+) new extents is to preform a taxon extent rollup. In most cases, we only create taxon distributions at the species level-- all level 6 taxa are input extents that are loaded via the db-tools. To get the distributions at a higher taxonomic rank (1-5), we "roll up" the distribution extents of lower ranks and combine them into one giant polygon, instead of manually creating distribution extents for the genus, family, order, etc. taxonomic ranks. As you move up the pyramid, the rollup operation should have smaller number of taxons to rollup, so higher-level rollups take longer to run.

1. Create a backup of the taxon_extent and taxon_extent_rollup tables: `select * into log.taxon_extent_2017_07_20 from distribution.taxon_extent;` and `select * into log.taxon_extent_rollup_2017_07_20 from distribution.taxon_extent_rollup;`

2. Before the actual taxon rollup, you will need to do a quick analysis. In the production int db, there is a function named master.taxon_functional_group_rollup_candidates which can be run for each level. (This function checks log.taxon_catalog, not sure why its the log.taxon_catalog and not master.taxon) It will output a list of taxa that you may want to review their fgi and suggest the one to use. Modify the functional groups accordingly before proceeding to the next step.

```
select * from master.taxon_functional_group_rollup_candidates(1);
select * from master.taxon_functional_group_rollup_candidates(2);
select * from master.taxon_functional_group_rollup_candidates(3);
select * from master.taxon_functional_group_rollup_candidates(4);
select * from master.taxon_functional_group_rollup_candidates(5);
select * from master.taxon_functional_group_rollup_candidates(6);
```
You can run the update script below.  
```
update master.taxon 
set functional_group_id = 23
where taxon_key in (list of taxon keys)
```

3. Remove all taxon extents that match the taxon extent rollups, and vice versa. Note you will need to populate the 'manual-override-list' in each query. To generate this list, you can run: `select string_agg(original_taxon_key::text, ',') from distribution.taxon_distribution_substitute where is_manual_override;`

* To remove the rows in the taxon extent table, run:

```
delete from distribution.taxon_extent e
 using distribution.taxon_extent_rollup r
 where e.is_rolled_up 
   and e.taxon_key not in (manual-override-list)
   and e.taxon_key = r.taxon_key;
```

* To remove the rows in the taxon extent rollup table, run:

`delete from taxon_extent_rollup where taxon_key not in (manual-override-list);`

4. Run a vacuum analyze on both tables: `vacuum analyze distribution.taxon_extent;` and `vacuum analyze distribution.taxon_extent_rollup;`

5. Now we can begin the actual rollup process. Begin with the highest level and progress upwards onto the taxon hierarchy. Set 'Target Taxon Level' to 5 and press the 'Rollup Lower Level Extents' button.

6. Once the rollup has completed for that level, continue onto the the next level. Repeat this process all the way to level 1.

# Other components of the Taxon Extent tool 

## Simplify Taxon Extent

Sometimes, the distributions we use are much too vertex-heavy and the shapefile is needlessly complex. This is often the case if we use taxon distribution extents from IUCN along a heavily variable coastline such as Norway's. In this case, we can simplify the shapefile polygon with the **Simplify Taxon Extent** component of the Taxon Extent tool. Simply put in the taxon key of the species you want to simplify and click the "Simplify Taxon Extent" button.

## Extract Taxon Extent

If you want to download shapefile polygons for whatever reason, you can use the **Extract Taxon Extent** component of the Taxon Extent tool. To download shapefiles, enter the taxon key of the species whose polygon you want in the "Taxon Key" field; enter what directory you want the Tool to output the polygon to in the "Taxon Extent Shape Output Directory" field. Click "Extract Taxon Extent" to extract the polygon. 