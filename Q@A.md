1.Dynamic SQL :
A dynamic SQL in a stored procedure is a single Transact-SQL statement or a set of statements stored in a variable and executed using a SQL command

A Dynamic SQL is needed when we need to retrieve a set of records based on different search parameters
The basic syntax for using EXECUTE command:

Hide   Copy Code
EXECUTE(@SQLStatement)
The basic syntax for using sp_executesql:

Hide   Copy Code
sp_executesql [@SQLStatement],[@ParameterDefinitionList],
[@ParameterValueList]


2.Triggers

https://www.c-sharpcorner.com/UploadFile/a53f1a/triggers-in-sql-server/

1.After (after action)
2.Instead of (before action)