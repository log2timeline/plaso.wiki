# Deprecation warning

**:warning: The Plaso Github wiki is now deprecated**

**:warning: Content was migrated to [ReadTheDocs](https://plaso.readthedocs.io/en/latest/)**

**:warning: The information below is likely to be out of date.**

**:warning: To update the current documentation, send a pull request for change to
a file in [the docs subdirectory](https://github.com/log2timeline/plaso/tree/master/docs) of the Plaso source tree.**


To download the latest version of Plaso you'll need to install the git tools:
```
sudo dnf install git
```

Checkout the plaso source from the git repo:
```
git clone https://github.com/log2timeline/plaso.git
```

To be able to run the plaso [development release](https://github.com/log2timeline/plaso/wiki/Releases-and-roadmap) on Fedora Core or equivalent you'll have to have installed the [dependencies](https://github.com/log2timeline/plaso/wiki/Dependencies).

Check if you have all the dependencies installed and have the right minimum version:
```
python utils/check_dependencies.py
```

**Note that some dependencies are actively under development and can be frequently updated, therefore we recommend checking the status of the dependencies regularly.**

## Development tools
If you intend to do development on plaso you'll also need to install some development tools:

* PyLint 1.7.x
* Python Mock
