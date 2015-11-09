#SQL Exec Application

To demonstrate the usage of SQL Exec, there's a program included which encapsulates SQL Script execution in a database IDE. This application can be used as an actual production tool to run large scripts on multiple databases at the same time.

##Application Features

###Connect to Multiple Database Servers at Once

On the left side of the application, there's a tree view which lists all connections and their database information. Currently, it's only two hierarchy levels (Server / Database), but it will be expanded to view tables, stored procedures, etc.

###Open Multiple Script Files at Once

Using Chrome Tabs, you can open multiple different SQL Script files at the same time. Each tab is self-contained, and has its own connection preferences and output window.

**NOTE**: _Only available in Version 2 Branch_

###Execute Script File on Multiple Databases at Once

You could either run a script on a single database, or run a script on multiple databases at the same time. Use the "Batch" button to pick multiple databases within the same current server connection.

###Error Reporting and Script Output Messages

When script errors or output messages occur, these are automatically displayed in the script output window at the bottom of each SQL Script window.

###Record Set Display in Grids

When a script block returns one or more record sets, they are automatically displayed in the script output window at the bottom of each SQL Script window. 

**NOTE**: _Not yet implemented in Version 2 Branch_

###SQL Script Syntax Highlighting

Using the SynEdit control, you can work on SQL Script files as a standard text editor, with open / save / save as / undo etc.

###Supports "Open With" (File Associations)

From Windows, you can set file associations to open `*.sql` files in the SQL Executer application. It will automatically open the file in a new script tab.

###Complete File New / Open / Save Functionality

This application acts as a complete text editor for SQL Script files, allowing you to work on multiple SQL Script files in a tabbed interface.

###Windows Jumplist with Recent History

When displaying the application icon on the Windows Taskbar, you can right-click the icon to view its jumplist, browsing Recent Files and Pinned Files.

###Command Line Parameters

You can optionally provide parameters when launching this application to automate some things, such as auto connect to server (via Connection String), Current Database Name, Output Mode (Execute or Resultset), Auto Execute, Quiet Mode, and Output File (the last 3 not yet implemented).

##Application Usage

1. Connect to Server (Green Plus near top left under "Connections")
2. Open or Type SQL Script
3. Select Current Database (or Click Batch for multiple)
4. Select Execute Method (Execute or Datasets)
5. Execute SQL Script (Click "Execute SQL")

