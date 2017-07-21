# Usage

The shell program data_pump.py (GUI) was created to tie all the different tools in the db-tools repo together into one GUI. It also simplifies database parameters specifications, which is entered only once, to open connections between the main database (Main DB) and the source database (from where data is to be pulled). 

* In the Command Prompt (CMD), navigate to the top directory of db-tools: `cd C:\Users\name\Documents\GitHub\db-tools`

* The GUI is called by `python data_pump.py`

The tabs in the GUI include everything listed in the db-tools [home page](https://github.com/SeaAroundUs/db-tools/wiki). For more information on each feature, check their individual pages. It is important to note here, however, that these tabs have been designed with a logical order. To [populate web QA](https://github.com/SeaAroundUs/lore/wiki/Populate-Web-QA-DB-with-Merlin-Allocation-&-Prodution-Integration-DB-tables), these tabs are executed sequentially.

# Setup

* Please ensure that you have python and that all of its packages have been [installed properly](https://github.com/SeaAroundUs/lore/wiki/Python). To ensure that your packages are present and updated, run `pip install -r requirements.txt` in the parent directory.