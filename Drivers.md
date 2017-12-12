This page lists currently known drivers and some brief instructions on creating new drivers.
# Driver List
* [MySQL](//github.com/mlaanderson/database-js-mysql)
* [PostgreSQL](//github.com/mlaanderson/database-js-postgresql)
* [SQLite](//github.com/mlaanderson/database-js-sqlite)
* [ActiveX Data Objects](//github.com/mlaanderson/database-js-adodb)
* [Firebase](//github.com/mlaanderson/database-js-firebase)
* [INI Files](//github.com/mlaanderson/database-js-ini)
* [Excel Files](//github.com/mlaanderson/database-js-xlsx)

# Implementing a New Driver
Writing a new wrapper around an existing database implementation in Node is fairly straight forward. The [database-js-mysql](//github.com/mlaanderson/database-js-mysql) wrapper is a good place to start. Generally the pattern will be like this:
~~~~
var baseDriver = require('base-driver');
var m_connection = Symbol('connection');

class Wrapper {
    constructor(connection) {
        this[m_connection] = connection;
    }

    query(sql) {
        var self = this;
        return new Promise((resolve, reject) => {
            self[m_connection].query(sql, (error, data, fields) => {
                if (error) {
                    reject(error);
                } else {
                    resolve(data);
                }                
            });
        });
    }

    execute(sql) {
        return new Promise((resolve, reject) => {
            self[m_connection].execute(sql, (error, data, fields) => {
                if (error) {
                    reject(error);
                } else {
                    resolve(data);
                }                
            });
        });
    }

    close() {
        var self = this;
        return new Promise((resolve, reject) => {
            self[m_connection].close((err) => {
                if (err) {
                    reject(err);
                } else {
                    resolve();
                }
            });
        });
    }
}

module.exports = {
    open: function(connection) {
        let base = baseDriver.createConnection({
            host: connection.Hostname || 'localhost',
            port: parseInt(connection.Port) || 3306,
            user: connection.Username,
            password: connection.Password,
            database: connection.Database
        })
        return new Wrapper(base);
    }
};
~~~~