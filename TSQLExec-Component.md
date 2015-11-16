#TSQLExec Component

Base Component for Executing SQL Scripts

**Methods**

* _procedure ParseSQL_ - Forcefully parse SQL into blocks (ignoring cache)
* _function Execute: TSQLExecResult_ - Perform execution of SQL Script (one block at a time)
* _function LineCount: Integer_ - Total number of SQL Script lines (in SQL property)
* _function BlockCount: Integer_ - Total number of SQL Script blocks (after parsed)

**Properties**

* _property Parsed: Boolean_ - Whether SQL Script has been parsed or not
* _property Blocks: [TSQLExecBlocks](https://github.com/djjd47130/sql-executer/wiki/TSQLExecBlocks-Object)_ - Access to list of individual blocks
* _property SQL: TStrings_ - SQL Script text to be executed
* _property Connection: TADOConnection_ - SQL Server connection to execute script on
* _property Options: TSQLExecOptions_ - Specific options to control execution
  * _soUseTransactions_ - Whether or not to use transaction mode
  * _soAbortOnFail_ - Whether or not to abort execution on script error
  * _soForceParse_ - Whether or not to forcefully parse (ignoring cache)
* _property ExecMode: TSQLExecMode_ - Whether to return record sets or not
  * _smExecute_ - Execute script without returning data
  * _smRecordsets_ - Execute script and return data
* _property SplitWord: String_ - Change keyword "GO" to something else

**Events**

* _property OnBlockStart: TSQLBlockEvent_ - When a block starts executing
* _property OnBlockFinish: TSQLBlockEvent_ - When a block finishes executing
