#TSQLExecBlocks Object

Encapsulates a list of individual blocks to be executed

**Methods**

* `function Add: [TSQLExecBlock](https://github.com/djjd47130/sql-executer/wiki/TSQLExecBlock%20Object)` - Creates a new block and adds it to the list
* `procedure Delete(const Index: Integer)` - Deletes a particular block by index
* `function Count: Integer` - Total number of blocks
* `function IndexOf(ABlock: [TSQLExecBlock](https://github.com/djjd47130/sql-executer/wiki/TSQLExecBlock%20Object)): Integer` - Returns index of a given block
* `procedure Clear` - Deletes all listed blocks

**Properties**

* `property Items[Index: Integer]: [TSQLExecBlock](https://github.com/djjd47130/sql-executer/wiki/TSQLExecBlock%20Object)` - Access to each individual block by index