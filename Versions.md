All versions follow the following syntax: `<major release>.<minor release>.<year>.<month>.<day>`

***
# Version Paradigm
## Major Release

A major release is something that lolPy acknowledges as being irreconcilably different with the preceding version(s). Whether in change of Python version implementation (e.g. Python gets upgraded from v3 to v4), Riot's API, or class architecture, the package is much different than previously created and requires refactoring of most, if not all, code that uses this package. Older versions are still allowable, but support of these versions will cease. 

## Minor Release

A minor release denotes a small change to lolPy. These changes will not require outside code to be fixed as the package is still operating as intended. These releases more likely will be due to small changes on RiotGames' end. Improvements are likely and will be identified, although old code will still work.

## Date

The last qualifiers simply imply that changes have been made, but nothing large enough to warrant a change of actual version number; this includes patches and code optimizations that do not change implementation.

***
# Versions
## 1.0.2014.11.11
First release of lolPy. Still not 100% complete, but most interesting information is retrievable and lolPy is effectively functional. Some json data has not been appropriately mapped, still treated as type `dict`.