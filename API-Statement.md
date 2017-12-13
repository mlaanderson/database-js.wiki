A Statement takes an SQL expression as a string and makes it executable or queryable against a database table.
## Syntax
``connection.createStatement( sql : string )``
### Arguments
#### sql
__Type__: string

The SQL expression used to form the statement.

### Methods
#### query
__Syntax__
````
connection.createStatement( ...args: Array<any> ) => Array<any>
````
##### Arguments
###### args
__Type__: Array&lt;any&gt;

The SQL string in the dialect of the underlying driver, with the exception that the parameter token is always a question mark ``?``.

##### Returns
__Type__: [Statement](API-Statement)

A statement object which will be used for further database actions. This statement is reusable.