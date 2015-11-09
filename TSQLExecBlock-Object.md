#TSQLExecBlock Object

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
