#How to Use SQL Exec

**Summary**

SQL Exec is a component (`TSQLExec`) which can be optionally installed into the Delphi IDE via any package. You attach it to a connection, assign some script, choose some options, set some optional events, and execute.

###TSQLExec (TComponent)

Base Component for Executing SQL Scripts

**Methods**

* constructor Create(AOwner: TComponent)
* destructor Destroy
* procedure ParseSQL
* function Execute: TSQLExecResult
* function LineCount: Integer
* function BlockCount: Integer

**Properties**

* property Parsed: Boolean
* property Blocks: TSQLExecBlocks
* property SQL: TStrings
* property Connection: TADOConnection
* property Options: TSQLExecOptions
* property ExecMode: TSQLExecMode
* property SplitWord: String

**Events**

* property OnBlockStart: TSQLBlockEvent
* property OnBlockFinish: TSQLBlockEvent
* property OnPrint: TSQLPrintEvent [Deprecated]

###TSQLExecBlock (TObject)

Contains information of a single SQL Script block

**Methods**

* constructor Create(AOwner: TSQLExecBlocks)
* destructor Destroy
* function DatasetCount: Integer

**Properties**

* property Index: Integer
* property Status: TSQLExecStatus
* property SQL: TStrings
* property Line: Integer;
* property Affected: Integer
* property Message: String
* property Errors: TStrings
* property Datasets[const Index: Integer]: TClientDataSet
