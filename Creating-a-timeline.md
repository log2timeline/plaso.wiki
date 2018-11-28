# Deprecation warning

**:warning: The Plaso Github wiki is now deprecated**

**:warning: Content was migrated to [ReadTheDocs](https://plaso.readthedocs.io/en/latest/)**

**:warning: The information below is likely to be out of date.**

**:warning: To update the current documentation, send a pull request for change to
a file in [the docs subdirectory](https://github.com/log2timeline/plaso/tree/master/docs) of the Plaso source tree.**


# Creating a timeline

## Using psteal
The quickest way to generate a timeline with Plaso is using the "psteal" frontend. A command line like so:
`psteal.py --source ~/cases/greendale/registrar.dd -o l2tcsv -w /tmp/registrar.csv` will produce a csv file containing all the events from an image, with some sensible defaults.