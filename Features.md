#SQL Exec Features

##Execute Large Script with "GO" Statements

Using Microsoft SQL Server Management Studio, and otherwise Microsoft SQL Server tools, you are able to use "GO" statements when executing script. However, ADO does not support "GO". A "GO" statement makes sure the previous command has completed before proceeding to the next command. So essentially, "GO" simply divides SQL commands from each other.

What SQL Exec does is break down the SQL script file and executes each "Block" of script at a time, between each "GO" statement. Each block then reports its own exceptions, output messages, and even recordsets.

[Read More on GO Statements](./How to Use GO Statements)

##Report Output Messages

Each individual block gets executed separately. Along with this, if any block produced any output messages (such as "PRINT" commands), they are available after each Block has finished executing.

[Read More on Output Messages](./How to Use Output Messages)

##Return Record Sets

Along with the Output Messages, you can also acquire multiple Record Sets after each block has finished executing. One single SQL block may produce multiple record sets, which are in turn transformed into a Client Dataset for convenience.

[Read More on Record Sets](./How to Use Record Sets)

##Use Transaction Mode

While running a large SQL script, you can optionally use SQL Server transaction mode. If while using this, a script error occurs anywhere, everything gets rolled back automatically. 

[Read More on Transaction Mode](./How to Use Transaction Mode)

##Measure Progress

As a plus of using this SQL Executer, since each block is split up in its own execution, you can also measure the progress of running a large script. For example, a script file over 30,000 lines of code, with over 2,000 "GO" statements. Use the events to update a progress bar or status bar.

##Change "GO" to anything else

As supported by the Microsoft tools, you can change SQL Exec so that it can split at any keyword of your choice, not just "GO". 
