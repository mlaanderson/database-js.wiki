A PreparedStatement takes an SQL expression as a string and makes it executable or queryable against a database table. A PreparedStatement is a [Statement](API-Statement) that always calls the [prepare](API-Statement#prepare) method in the constructor.

* [Syntax](#syntax)
* [Properties](#properties)
* [Methods](#methods)
# Syntax
``connection.prepareStatement( sql : string )``

## Arguments
| Parameter | Type | Description |
|-----------|------|-------------|
| sql       |string|The SQL expression used to form the statement.|


<hr/>

# Methods
## query
Sends a query to the database after escaping and substituting any parameters passed in.

### Syntax
``statement.query( ...args: Array<any> ) => Promise<Array<any>>``

### Arguments
| Parameter | Type | Description |
|-----------|------|-------------|
| args | Array&lt;any&gt; | A [rest parameter](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Functions/rest_parameters) array of values to be substituted for the ``?`` tokens in the SQL. <br/> The number of parameters must match the number of ``?`` tokens. |

### Returns
| Type | Description |
|------|-------------|
| Promise&lt;Array&lt;Object&gt;&gt; | An arry of database rows represented as JSON objects. |

## execute
Executes a statement on the database after escaping and substituting any parameters passed in.

### Syntax
``statement.execute( ...args: Array<any> ) => any``

### Arguments
| Parameter | Type | Description |
|-----------|------|-------------|
| args | Array&lt;any&gt; | A [rest parameter](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Functions/rest_parameters) array of values to be substituted for the ``?`` tokens in the SQL. <br/> The number of parameters must match the number of ``?`` tokens. |

### Returns
| Type | Description |
|------|-------------|
| Promise&lt;Any&gt; | If the underlying driver returns anything, it will be returned in a promise. <br/> Not all drivers or databases have a return from an execute. |
