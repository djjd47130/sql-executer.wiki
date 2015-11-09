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
6. Execute script and read result
  * Call `TSQLExec.Execute`
  * Read function result (`TSQLExecResult`) to determine success or failure
  * `OnBlockFinish` event should be used for reading output messages and datasets

***
###Documentation

* [TSQLExec Component](./TSQLExec Component)
* [TSQLExecBlock Object](./TSQLExecBlock Object)

