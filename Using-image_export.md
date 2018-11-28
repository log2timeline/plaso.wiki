# Deprecation warning

**:warning: The Plaso Github wiki is now deprecated**

**:warning: Content was migrated to [ReadTheDocs](https://plaso.readthedocs.io/en/latest/)**

**:warning: The information below is likely to be out of date.**

**:warning: To update the current documentation, send a pull request for change to
a file in [the docs subdirectory](https://github.com/log2timeline/plaso/tree/master/docs) of the Plaso source tree.**


**PAGE WIP**

**image_export** is a command line tool to export file content from a storage media image or device based on various filter criteria, such as extension names, filter paths, file format signature identifiers, file creation date and time ranges, etc.

## Usage

To get a full list of parameters that can be passed to the tool use the ``-h`` or ``--help`` switch.

There are several ways to define how you want to find the files to extract:
 + Based on path, filename or extension name
 + Based on time range
 + Based on format signature

### Path, filename or extension

discuss here:

```
--names NAMES
```

```
-f FILE_FILTER
```
[collection filters](https://github.com/log2timeline/plaso/wiki/Collection-Filters)

```
-x EXTENSIONS, --extensions EXTENSIONS
```

## Time range

--date-filter TYPE_START_END, --date_filter TYPE_START_END

## Format signature

 --signatures IDENTIFIERS

## Other options

Talk about:
--data 
-w PATH

--include_duplicates

--no_vss
--vss_stores VSS_STORES
