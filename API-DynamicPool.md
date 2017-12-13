The DynamicPool is a [Pool](Examples-Pools.md) implementation where the pools for a given connection URL are dynamic. That is two constructors with the same URL will not use the same pool of connections.



* [Syntax](#syntax)
* [Properties](#properties)
* [Methods](#methods)
# Syntax
```javascript
new DynamicPool( connection: string | ConnectionObject, poolSize: integer, driver?: DatabaseDriver )
```

## Arguments
| Parameter | Type | Description |
|-----------|------|-------------|
| connection | string or [ConnectionObject](API-ConnectionObject) | Defines the connection parameters for all connections in the pool. |
| poolSize | integer | Defines the number of connections in the pool. |
| driver | [DatabaseDriver](Drivers) | An optional parameter. Used to pass in a specific driver class. If this is specified, the driver name is ignored in the connection argument.|

<hr/>

# Properties
| Property | Type | Description |
|----------|------|-------------|
| Available | integer | Returns the number of available connections in the pool. |
| InUse | integer | Returns the number of connection in use from the pool. |
| Count | integer | Returns the total number of connections n the pool |

<hr/>

# Methods
## getConnection
Retrieves an available connection from the pool, or adds one if required.

### Syntax
```javascript
getConnection() => PooledConnection
```

### Returns
| Type | Description |
|------|-------------|
| [PooledConnection](API-PooledConnection) | The next available connection from the pool. <br/> If no connections are available, a new one is created. |

## close
Closes the pool and forces all connections in the pool to close;

### Syntax
```javascript
close() => Promise<boolean>
```

### Returns
| Type | Description |
|------|-------------|
| Promise&lt;boolean&gt; | A boolean promise that resolves when all the connections in the pool have been closed. |