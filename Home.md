# Release-notes
This section describes the major updates for each version of the seleniumMvnScreenshot plugin.

## 1.0
1. Improved reflection processing. Now the plugin detect WebDriver within all scope of the fields (private, protected, public, default) within a class. Public methods, including inherited one, are taking into account as well.
2. Add unit tests mainly for testing reflection corner cases.
 