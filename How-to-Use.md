#How to Use SQL Exec

_Unit: `SQLExec.pas`_

###Summary

SQL Exec is a component (`TSQLExec`) which can be optionally installed into the Delphi IDE via any package. You attach it to a connection, assign some script, choose some options, set some optional events, and execute.

###Basic Usage

1. Create an instance of `TSQLExec` component
2. Assign a `TADOConnection` component to the `Connection` property
3. Assign SQL Text to the `SQL` property
4. Choose specific options
5. Assign event handlers
  * `OnBlockStart` - When a particular block starts execution
  * `OnBlockFinish` - When a particular block finishes execution
  * `OnPrint` - When a particular block returns "PRINT" message [Deprecated]
6. Execute script and read result
  * Call `TSQLExec.Execute`
  * Read function result (`TSQLExecResult`) to determine success or failure
  * `OnBlockFinish` event should be used for reading output messages and datasets

###TSQLExec (TComponent)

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

###TSQLExecBlock (TObject)

Contains information of a single SQL Script block

**Methods**

* `function DatasetCount: Integer` - Total number of datasets in block result

**Properties**

* `property Index: Integer` - Position of block within SQL Script
* `property Status: TSQLExecStatus` - Current or resulting status of block execution
* `property SQL: TStrings` - SQL Script specific to block
* `property Line: Integer` - Starting line number of block within SQL Script
* `property Affected: Integer` - Total rows affected in execution
* `property Message: String` - Error message of execution
* `property Errors: TStrings` - List of output messages (such as "PRINT")
* `property Datasets[const Index: Integer]: TClientDataSet` - Access to individual dataset in result
