#SQL Exec Changelog (V2)

**JD - 2015-11-09**

* Started Changelog
* Removed unimplemented "PRINT" handling in favor of output messages (or errors)
* Removed unimplemented "USE" handling
* Removed unnecessary option "soForceParse"
* Worked on `SQLExecThread.pas` to implement thread to process jobs
  * Partially working, needs more event feedback and error handling

**JD - 2015-11-13**

* Cleaned up UI - more crisp and clean
  * Removed tabs from object detail box
  * Implemented busy spinner in Chrome Tabs
* Worked on thread to be more stable (still needs work)
* Implemented app close save prompt
* Worked on handling database drop-down issues (still needs work)

**JD - 2015-11-14**

* Expanded on command line parameters
* Started implementing enforcement of single instance
  * Still needs work - currently always uses 1 instance
  * Need to finish passing command line parameters
* Moved application files into new "App" directory
* Moved Chrome Tabs control to top of form

**JD - 2015-11-15**

* Fixed issues with current connection / current database refreshing
* Finished implementing script editing status bar

**JD - 2015-11-18**

* Major work on Recents using unit `adpMRU.pas`
* Cleaned up compiler hints/warnings
* Added `CmdLine.pas` - `TCmdLine` for parsing command line
* Created primitive Home tab contents
