A Connection provides a single connection to a database source. It provides the ability to interact with a database through a common set of commands.

* [Syntax](#syntax)
* [Properties](#properties)
* [Methods](#methods)
# Syntax
```javascript
new Connection( connection: string|ConnectionObject, driver?: DatabaseDriver )
```

## Arguments
| Parameter | Type | Description |
|-----------|------|-------------|
|connection | string or [ConnectionObject](API-ConnectionObject) | Defines the connection parameters, including driver name, host name, credentials and database |
|driver?    | [DatabaseDriver](Drivers)                          | Optional. Used to pass in a specific driver class. If this is specified, the driver name is ignored in the connection argument. |

<hr/>

# Properties
| Property | Type | Description |
|----------|------|-------------|
| URL      | string | The derived connection URL string. Whether the connection is parsed from a passed string, or derived from a ConnectionObject, this property is always made up of the underlying ConnectionObject properties. This means it may be different from the passed value. |
| Driver   | [DatabaseDriver](Drivers) | Returns a reference to the class used for the database driver. |

<hr/>

# Methods
## createStatement
Creates a new statement for querying or executing against the database.

### Syntax 
```javascript
connection.createStatement( sql: string ) => Statement
```

### Arguments
| Parameter | Type | Description |
|-----------|------|-------------|
| sql       | string | The SQL string in the dialect of the underlying driver, with the exception that the parameter token is always a question mark ``?``. |

### Returns
| Type | Description |
|------|-------------|
| [Statement](API-Statement) | A statement object which will be used for further database actions. This statement is reusable. |

## prepareStatement
Creates a new prepared statement for querying or executing against the database. 

This is the preferred method for creating reusable statements as it forces the preparation of the statement which significantly reduces the risk of SQL injection attacks.

### Syntax 
```javascript
connection.prepareStatement( sql: string ) => PreparedStatement
```

### Arguments
| Parameter | Type | Description |
|-----------|------|-------------|
| sql       | string | The SQL string in the dialect of the underlying driver, with the exception that the parameter token is always a question mark ``?``. |

### Returns
| Type | Description |
|------|-------------|
| [PreparedStatement](API-PreparedStatement) | A prepared statement object which will be used for further database actions. This statement is reusable. |

## close
Closes the current connection.

### Syntax 
```javascript
connection.close() => Promise<boolean>
```

### Returns
| Type | Description |
|------|-------------|
| Promise&lt;boolean&gt; | A boolean promise that always resolves to true unless an error occurs in which case the promise is rejected. |

## isTransactionSupported
Indicates whether the underlying driver supports transactions.

### Syntax 
```javascript
connection.isTransactionSupported() => boolean
```

### Returns
| Type | Description |
|------|-------------|
| boolean | True if the driver supports transactions. <br/> False if it does not or if the driver is a pre 1.3.0 driver which does not indicate transaction support.|

## inTransaction
Indicates whether the underlying driver is currently in a transaction.

### Syntax 
```javascript
connection.inTransaction() => boolean
```

### Returns
| Type | Description |
|------|-------------|
| boolean | True if the driver is currently in a transaction. <br/>False if it is not in a transaction or does not support transactions.|

## beginTransaction
Begins a transaction on the underlying driver. Returns a promise to indicate if the transaction was successfully started.

### Syntax 
```javascript
connection.beginTransaction() => Promise<boolean>
```

### Returns
| Type | Description |
|------|-------------|
| Promise&lt;boolean&gt; | Resolves to true if a transaction was started and false if one was not started. Transactions can fail to start if the driver does not support transactions. |

## commit
Commits a transaction on the underlying driver. Returns a promise to indicate if the transaction was successfully committed.

### Syntax 
```javascript
connection.commit() => Promise<boolean>
```

### Returns
| Type | Description |
|------|-------------|
| Promise&lt;boolean&gt; | Resolves to true if a transaction was committed and false if one was not committed. Transactions can fail to commit if no transaction was started, or if the driver does not support transactions. |

## rollback
Rolls back a transaction on the underlying driver. Returns a promise to indicate if the transaction was successfully rolled back.

### Syntax 
```javascript
connection.rollback() => Promise<boolean>
```

### Returns
| Type | Description |
|------|-------------|
| Promise&lt;boolean&gt; | Resolves to true if a transaction was rolled back and false if one was not rolled back. Transactions can fail to rolled back if no transaction was started, or if the driver does not support transactions. |

