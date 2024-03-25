Real-time business intelligence (RTBI) is the process of providing information about business operations as they occur.

Business operations, as they occur, are fed into the RTBI system in real-time (or near real-time), showcasing the current state of the company; thus allowing not only the classic views of the past from the DW system but also providing real-time tactical support to drive immediate company actions in response to occurring events.

One of the technologies that best provides the ability for Real-Time data loading is CDC (Change Data Capture).

CDC is a set of software standards used to determine (and track) the data that has been changed so that an action can be taken using the altered data. Furthermore, Change Data Capture (CDC) is a data integration approach that relies on identifying, capturing, and delivering the changes made to corporate data sources.

Example of how to enable CDC in SQL Server 2008:

1- The SQL Server 2008 Agent Service needs to be active.

2- Code to enable CDC.

/Enable the Database for CDC usage/ USE DB_NAME GO exec sys.sp_cdc_enable_db

-- Shows the DBs with CDC enabled select name, is_cdc_enabled from sys.databases

/Enable the table for CDC/ exec sys.sp_cdc_enable_table @source_schema = 'dbo', @source_name = 'TABLE_NAME', @role_name = 'CDCRole', @supports_net_changes = 1

/This example enables tracking for columns/ EXEC sys.sp_cdc_enable_table @source_schema = N'dbo', @source_name = N'TABLE_NAME', @role_name = NULL, @captured_column_list = '[COLUMN_NAME1],[ COLUMN_NAME2]'

/List Tables tracked by CDC/ select name, type, type_desc, is_tracked_by_cdc from sys.tables where is_tracked_by_cdc = 1

-- or

EXEC sys.sp_cdc_help_change_data_capture