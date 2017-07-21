# Usage

The distribution tool allows you to regenerate the distribution maps of species based on their taxon extents and taxon habitat indices.

# Setup

* Please ensure that you have python and that all of its packages have been [installed properly](https://github.com/SeaAroundUs/lore/wiki/Python). To ensure that your packages are present and updated, run `pip install -r requirements.txt` in the parent directory.

* Before utilizing this module, there are many important requirements that must be fulfilled:

1. In order for this module to work correctly, you need to Pull the species-distribution repository. Once the pull is complete, in the Command Prompt (CMD), change directory (cd) to the top directory of the species-distribution repo `cd <species-distribution directory>` and run `python setup.py install` to re-install the package. Close and/or restart your distribution.py or data_pump.py modules if they are open to ensure you pick up the new code.

2. You must ensure that the taxon rollups have been completed in the [taxon_extent.py](https://github.com/SeaAroundUs/db-tools/wiki/Taxon-Extent) tool before regenerating distributions.

3. All distribution-relatied validation rules should report no errors-- with the exception of the 'no distributions generated yet' validation rule.

* In the Command Prompt (CMD), change directory (cd) to the top directory of the db-tools repo: `cd <db-tools directory>`

* Run: `python distribution.py`

* Enter the [credentials](https://github.com/SeaAroundUs/db-tools/wiki/DB-Connection) for the QA or production server and then press the Test Connection button.

# Updating distributions

__Note:__ You will essentially need to modify the list of taxon keys and the force toggle only. Each field is described below, but will likely be kept on its default settings.

1. In the 'Taxon Keys (comma-separated)' field, add all the taxa that you want to regenerate. You may add a single taxon key, or specify a list of taxon keys by separating them with commas (ex. 123445, 238923,1111111). This field also accepts lists with the following format, {123445,238923,1111111}, so that you can copy the data from a postgres array directly and paste it here (the program will strip the braces for you). __If you leave this field blank, it will process ALL taxon keys.__

2. The 'Number of concurrent processes' field can be used to speed up the map generation. On a dev server, the most suggested is 16; for personal computers, do not run anything beyond 8 processes.

3. The 'Force overwrite toggle' field is to force a regeneration of distribution result for a taxon that already has prior results. If the taxon key has no entry in the distribution table, this can be left off.

4. The 'Verbose output toggle' field is to print out more helpful information while the tool is running and can be left on its default setting (on).

5. The 'Numpy exception toggle' field is for debug only. It is an esoteric field and can be left on its default setting (off).

6. The 'Number of taxa to process (0 = All)' field indicates how many taxa from the taxon key list provided in step 1 is processed. This can be left on its default setting (0).