Extends the [Connection](API-Connection) class to allow it to interact with a pool.

## Syntax
````
new PooledConnection( pool: StaticPool|DynamicPool, connection: string|ConnectionObject, driver?: DatabaseDriver )
````
### Arguments
#### pool
__Type__: [StaticPool](API-StaticPool) | [DynamicPool](API-DynamicPool)

Defines the pool to which this connection belongs.

#### connection
__Type__: string or [ConnectionObject](API-ConnectionObject)

Defines the connection parameters, including driver name, host name, credentials, and database.

#### driver
__Type__: [DatabaseDriver](Drivers)

An optional parameter. Used to pass in a specific driver class. If this is specified, the driver name is ignored in the connection argument.

### Properties
#### URL - Inherited
__Type__: string

__Access__: read only

Returns the derived connection URL string. Whether the connection is parsed from a passed string, or derived from a ConnectionObject, this property is always made up of the underlying ConnectionObject properties. This means it may be different from the passed value.

#### Driver - Inherited
__Type__: [DatabaseDriver](Drivers)

__Access__: read only

Returns a reference to the class used for the database driver.

### Methods
#### createStatement - Inherited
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

#### prepareStatement - Inherited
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

#### close - Inherited
__Syntax__
````
connection.close() => Promise<boolean>
````

Releases the connection back to the pool

##### Returns
__Type__: Promise<boolean>

Returns a boolean promise that always resolves to true unless an error occurs in which case the promise is rejected.

#### isTransactionSupported - Inherited
__Syntax__
````
connection.isTransactionSupported() => boolean
````
Indicates whether the underlying driver supports transactions.

##### Returns
__Type__: boolean

Returns true if the driver supports transactions, false if it does not or if the driver is a pre 1.3.0 driver which does not indicate transaction support.

#### inTransaction - Inherited
__Syntax__
````
connection.inTransaction() => boolean
````
Indicates whether the underlying driver is currently in a transaction.

##### Returns
__Type__: boolean

Returns true if the driver is currently in a transaction, false if it is not in a transaction or does not support transactions.

#### beginTransaction - Inherited
__Syntax__
````
connection.beginTransaction() => Promise<boolean>
````
Begins a transaction on the underlying driver. Returns a promise to indicate if the transaction was successfully started.

##### Returns
__Type__: Promise<boolean>

Returns a boolean promise which resolves to true if a transaction was started and false if one was not started. Transactions can fail to start if the driver does not support transactions.

#### commit - Inherited
__Syntax__
````
connection.commit() => Promise<boolean>
````
Commits a transaction on the underlying driver. Returns a promise to indicate if the transaction was successfully committed.

##### Returns
__Type__: Promise<boolean>

Returns a boolean promise which resolves to true if a transaction was committed and false if one was not committed. Transactions can fail to commit if no transaction was started, or if the driver does not support transactions.

#### rollback - Inherited
__Syntax__
````
connection.rollback() => Promise<boolean>
````
Rolls back a transaction on the underlying driver. Returns a promise to indicate if the transaction was successfully rolled back.

##### Returns
__Type__: Promise<boolean>

Returns a boolean promise which resolves to true if a transaction was rolled back and false if one was not rolled back. Transactions can fail to rolled back if no transaction was started, or if the driver does not support transactions.

