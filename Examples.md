This page contains links to various examples for users of the [database-js](Home) module(s).

# Connections
* [MySQL](Examples-MySQL-Connection)
* [PostgreSQL](Examples-PostgreSQL-Connection)
* [SQLite](Examples-SQLite-Connection)
* [ActiveX Data Objects](Examples-ADODB-Connection)
* [Firebase](Examples-Firebase-Connection)
* [INI files](Examples-INI-Connection)
* [Excel files](Examples-XLSX-Connection)
* [CSV files](Examples-CSV-Connection)
* [JSON files][Examples-JSON-Connection)

# Prepared Statements
Prepared statements are the preferred way to construct SQL statements with parameters. They are used to reduce the risk of [SQL injection](https://en.wikipedia.org/wiki/SQL_injection) [attacks](https://xkcd.com/327/)

* [Queries](Examples-PreparedStatement-Query)
* [Inserts](Examples-PreparedStatement-Insert)
    * [Insert or Update](Examples-PreparedStatement-Insert#insert-into-or-update)

# Transactions
Transactions, on supported databases, allow a series of statements to be executed and then either committed or rolled back as a batch. This allows more complex logic to be performed on the database back-end.

[Transaction Example](Examples-Transactions)

# Pools
Pools allow a number of database connections to be shared. This is useful in configuration where creating new connections is expensive in time, memory or processing power.

[Pool Examples](Examples-Pools)