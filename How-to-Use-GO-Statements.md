A "GO" statement is a special command used in SQL Script, but is specific to Microsoft SQL Server tools. By default, only MS tools (and some others specifically designed for the task) are able to execute any script with "GO" statements.

When "GO" is used, it divides up "blocks" of SQL Script. Everything between two "GO" statements is a single block, which in turn gets executed by itself, outside of the context of the rest of the script. A single block may return one or more output messages, or one or more record sets. Doing this ensures that any previous SQL command completes before moving onto the next SQL command.

SQL Exec automatically parses any SQL script and divides it at each "GO" statement into separate blocks. It then iterates through those blocks and executes them one by one. There's always one more block than there is a "GO" statement - so a script file with 100 "GO" statements will have 101 blocks (considering text before and after each "GO".)

Microsoft tools allow you to change / customize this keyword to your preference. Let's say, instead of "GO" you wanted to have "DOIT". You could assign this custom string to `TSQLExec.SplitWord` to instruct the executer to look for your custom keyword instead of "GO".

The whole purpose of this library is to split script up into blocks using these "GO" keywords. Therefore, this particular section will not elaborate on how to use a "GO" statement, other than a sample...

    CreateSomeTable
    GO

    CreateStoredProcRequiringTable
    GO

In certain instances, if that stored procedure required that new table, there's a chance that new table won't actually be finished creating by the time the stored procedure is created. Using "GO" between these guarantees that the table has been created before creating the SP which requires it. Without it, it could report an output message warning you of this mishap.
