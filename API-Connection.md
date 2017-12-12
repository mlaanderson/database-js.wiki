## Syntax
````
new Connection( connection: string|ConnectionObject, driver?: DatabaseDriver )
````
### Arguments
#### connection
__Type__: string or [ConnectionObject](API-ConnectionObject)

Defines the connection parameters, including driver name, host name, credentials, and database.

#### driver
__Type__: [DatabaseDriver](Drivers)

An optional parameter. Used to pass in a specific driver class. If this is specified, the driver name is ignored in the connection argument.

### Properties
#### URL
__Type__: string

__Access__: read only

Returns the derived connection URL string. Whether the connection is parsed from a passed string, or derived from a ConnectionObject, this property is always made up of the underlying ConnectionObject properties. This means it may be different from the passed value.

#### Driver
__Type__: [DatabaseDriver](Drivers)

__Access__: read only

Returns a reference to the class used for the database driver.

### Methods
#### createStatement
__Syntax__
````
connection.createStatement( sql: string ) => Statement
````
##### Arguments
###### sql
__Type__: string

The SQL string in the dialect of the underlying driver, with the exception that the parameter token is always a question mark ``?``.

##### Returns
__Type__: [Statement](API-Statement)

A statement object which will be used for further database actions. This statement is reusable.

#### prepareStatement
__Syntax__
````
connection.prepareStatement( sql: string ) => PreparedStatement
````
##### Arguments
###### sql
__Type__: string

The SQL string in the dialect of the underlying driver, with the exception that the parameter token is always a question mark ``?``.

##### Returns
__Type__: [PreparedStatement](API-PreparedStatement)

A prepared statement object which will be used for further database actions. This statement is reusable.

This is the preferred method for creating reusable statements as it forces the preparation of the statement which significantly reduces the risk of SQL injection attacks.

#### close
__Syntax__
````
connection.close() => Promise<true>
````