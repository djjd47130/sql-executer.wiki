#TSQLExecBlocks Object

Encapsulates a list of individual blocks to be executed

**Methods**

* _function Add: [TSQLExecBlock](https://github.com/djjd47130/sql-executer/wiki/TSQLExecBlock%20Object)_ - Creates a new block and adds it to the list
* _procedure Delete(const Index: Integer)_ - Deletes a particular block by index
* _function Count: Integer_ - Total number of blocks
* _function IndexOf(ABlock: [TSQLExecBlock](https://github.com/djjd47130/sql-executer/wiki/TSQLExecBlock%20Object)): Integer_ - Returns index of a given block
* _procedure Clear_ - Deletes all listed blocks

**Properties**

* _property Items[Index: Integer]: [TSQLExecBlock](https://github.com/djjd47130/sql-executer/wiki/TSQLExecBlock%20Object)_ - Access to each individual block by index