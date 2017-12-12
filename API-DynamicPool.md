The DynamicPool is a [Pool](Examples-Pools.md) implementation where the pools for a given connection URL are dynamic. That is two constructors with the same URL will not use the same pool of connections.

## Syntax
````
var pool = new DynamicPool( connection: string | ConnectionObject, poolSize: integer, driver?: DatabaseDriver )
````
### Arguments
#### connection
__Type__: string or [ConnectionObject](API-ConnectionObject)

Defines the connection parameters for all connections in the pool.

#### poolSize
__Type__: integer

Defines the number of connections in the pool.

#### driver
__Type__: [DatabaseDriver](Drivers)

An optional parameter. Used to pass in a specific driver class. If this is specified, the driver name is ignored in the connection argument.

### Properties
#### Available
__Type__: integer

Returns the number of available connections in the pool.

#### InUse
__Type__: integer

Returns the number of connection in use from the pool.

#### Count
__Type__: integer

Returns the total number of connections n the pool

### Methods
#### getConnection() => PooledConnection
Retrieves an available connection from the pool, or adds one if required.

__Returns__: [PooledConnection](API-PooledConnection)

#### close() => Promise<boolean>
Closes the pool and forces all connections in the pool to close;

__Returns__: Promise<boolean>

Returns a boolean promise that resolves when all the connections in the pool have been closed.