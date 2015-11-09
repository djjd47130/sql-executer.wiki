#How to Use SQL Exec

###Summary

SQL Exec is a component (`TSQLExec`) which can be optionally installed into the Delphi IDE via any package. You attach it to a connection, assign some script, choose some options, set some optional events, and execute.

###Basic Usage

1. Create an instance of `TSQLExec` component
2. Assign a `TADOConnection` component to the `Connection` property
3. Assign SQL Text to the `SQL` property
4. Choose specific options
  * Options: `soUseTransactions` - Whether or not to use transaction mode
  * Options: `soAbortOnFail` - Whether or not to abort execution on script error
  * Options: `soForceParse` - Whether or not to forcefully parse (ignoring cache)
  * Options: `soPrintOutput` - Whether or not to detect print statements [Deprecated]
  * `ExecMode` - Whether to execute with or without record sets
  * `SplitWord` - Change keyword "GO" to something else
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

* `constructor Create(AOwner: TComponent)` - 
* `destructor Destroy` - 
* `procedure ParseSQL` - 
* `function Execute: TSQLExecResult` - 
* `function LineCount: Integer` - 
* `function BlockCount: Integer` - 

**Properties**

* `property Parsed: Boolean` - 
* `property Blocks: TSQLExecBlocks` - 
* `property SQL: TStrings` - 
* `property Connection: TADOConnection` - 
* `property Options: TSQLExecOptions` - 
* `property ExecMode: TSQLExecMode` - 
* `property SplitWord: String` - 

**Events**

* `property OnBlockStart: TSQLBlockEvent` - 
* `property OnBlockFinish: TSQLBlockEvent` - 

###TSQLExecBlock (TObject)

Contains information of a single SQL Script block

**Methods**

* `constructor Create(AOwner: TSQLExecBlocks)` - 
* `destructor Destroy` - 
* `function DatasetCount: Integer` - 

**Properties**

* `property Index: Integer` - 
* `property Status: TSQLExecStatus` - 
* `property SQL: TStrings` - 
* `property Line: Integer` - 
* `property Affected: Integer` - 
* `property Message: String` - 
* `property Errors: TStrings` - 
* `property Datasets[const Index: Integer]: TClientDataSet` - 
