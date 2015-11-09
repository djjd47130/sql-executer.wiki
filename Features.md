#SQL Exec Features

##Execute Large Script with "GO" Statements

Using Microsoft SQL Server Management Studio, and otherwise Microsoft SQL Server tools, you are able to use "GO" statements when executing script. However, ADO does not support "GO". A "GO" statement makes sure the previous command has completed before proceeding to the next command. So essentially, "GO" simply divides SQL commands from each other.

What SQL Exec does is break down the SQL script file and executes each "Block" of script at a time, between each "GO" statement. Each block then reports its own exceptions, output messages, and even recordsets.

##Report Output Messages

Each individual block gets executed separately. Along with this, if any block produced any output messages (such as "PRINT" commands), they are available after each Block has finished executing.
