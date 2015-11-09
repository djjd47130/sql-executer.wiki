#TSQLExec Component

Base Component for Executing SQL Scripts

**Methods**

* `procedure ParseSQL` - Forcefully parse SQL into blocks (ignoring cache)
* `function Execute: TSQLExecResult` - Perform execution of SQL Script (one block at a time)
* `function LineCount: Integer` - Total number of SQL Script lines (in SQL property)
* `function BlockCount: Integer` - Total number of SQL Script blocks (after parsed)

**Properties**

* `property Parsed: Boolean` - Whether SQL Script has been parsed or not
* `property Blocks: TSQLExecBlocks` - Access to list of individual blocks
* `property SQL: TStrings` - SQL Script text to be executed
* `property Connection: TADOConnection` - SQL Server connection to execute script on
* `property Options: TSQLExecOptions` - Specific options to control execution
  * `soUseTransactions` - Whether or not to use transaction mode
  * `soAbortOnFail` - Whether or not to abort execution on script error
  * `soForceParse` - Whether or not to forcefully parse (ignoring cache)
  * `soPrintOutput` - Whether or not to detect print statements [Deprecated]
* `property ExecMode: TSQLExecMode` - Whether to return record sets or not
  * `smExecute` - Execute script without returning data
  * `smRecordsets` - Execute script and return data
* `property SplitWord: String` - Change keyword "GO" to something else

**Events**

* `property OnBlockStart: TSQLBlockEvent` - When a block starts executing
* `property OnBlockFinish: TSQLBlockEvent` - When a block finishes executing
