## Jet
Jet is a framework for writing type-safe SQL queries in Go, with ability to easily 
convert database query result to desired arbitrary structure. Jet currently supports PostgreSQL, MySQL and MariaDB.
Support for additional databases will be added in future jet releases.

Jet is the easiest and fastest way to write complex SQL queries and map database query result 
into complex object composition destination.
![jet](./image/jet.png)


### Installation

Use the bellow command to install jet
```sh
$ go get -u github.com/go-jet/jet
```

Install jet generator to GOPATH bin folder. This will allow generating jet files from the command line.

```sh
go install github.com/go-jet/jet/cmd/jet
```
_*Make sure GOPATH bin folder is added to the PATH environment variable._

### Table of contents


* [Home](https://github.com/go-jet/jet/wiki/)
* [Generator](https://github.com/go-jet/jet/wiki/Generator)
* [Model files](https://github.com/go-jet/jet/wiki/Model-data)
* [SQL Builder](https://github.com/go-jet/jet/wiki/SQL-Builder) 
    * [Expressions](https://github.com/go-jet/jet/wiki/Expressions)
    * [Statements](https://github.com/go-jet/jet/wiki/Statements)
        * [SELECT](https://github.com/go-jet/jet/wiki/SELECT)
        * [INSERT](https://github.com/go-jet/jet/wiki/INSERT)
        * [UPDATE](https://github.com/go-jet/jet/wiki/UPDATE)
        * [DELETE](https://github.com/go-jet/jet/wiki/DELETE)
        * [LOCK](https://github.com/go-jet/jet/wiki/LOCK)
* [Scan to arbitrary destination](https://github.com/go-jet/jet/wiki/Scan-to-arbitrary-destination)

