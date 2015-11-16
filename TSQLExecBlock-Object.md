#TSQLExecBlock Object

Contains information of a single SQL Script block

**Methods**

* _function DatasetCount: Integer_ - Total number of datasets in block result

**Properties**

* _property Index: Integer_ - Position of block within SQL Script
* _property Status: TSQLExecStatus_ - Current or resulting status of block execution
  * _sePending_ - Block is waiting to be executed
  * _seExecuting_ - Block is currently being executed
  * _seSuccess_ - Block successfully executed
  * _seFail_ - Block failed to execute
* _property SQL: TStrings_ - SQL Script specific to block
* _property Line: Integer_ - Starting line number of block within SQL Script
* _property Affected: Integer_ - Total rows affected in execution
* _property Message: String_ - Error message of execution
* _property Errors: TStrings_ - List of output messages (such as "PRINT")
* _property Datasets[const Index: Integer]: TClientDataSet_ - Access to individual dataset in result
