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