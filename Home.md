
## Jet
Jet is a framework for writing type-safe SQL queries in Go, with ability to easily 
convert database query result to desired arbitrary object structure.  
Jet currently supports `PostgreSQL`, `MySQL`, `MariaDB` and `SQLite`. Future releases will add support for additional databases.

Jet is the easiest and fastest way to write complex SQL queries and map database query result 
into complex object composition. __It is not an ORM.__  
![jet](./image/jet.png)  

### Motivation

https://medium.com/@go.jet/jet-5f3667efa0cc 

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

### Usage



Jet requires already defined database schema(with tables, views, enums etc), so that `jet` generator can generate SQL Builder and Model files. File generation is very fast, and can be added as every pre-build step. 
Sample command:
```sh
jet -source=PostgreSQL -host=localhost -port=5432 -user=jet -password=pass -dbname=jetdb -schema=dvds -path=some_path
```
Detail info about jet generator can be found at [Generator](https://github.com/go-jet/jet/wiki/Generator).


Then next step is to import generated SQL Builder and Model files and write SQL queries in Go:
```go
import . "some_path/.gen/jetdb/dvds/table"
import "some_path/.gen/jetdb/dvds/model"
```

To write SQL queries for PostgreSQL import:
```go
. "github.com/go-jet/jet/postgres"
```

To write SQL queries for MySQL and MariaDB import:
```go
. "github.com/go-jet/jet/mysql"
```
_*Dot import so that Go code resemble as much as native SQL. Dot import is not mandatory._

Write SQL: 
```java
// sub-query
rRatingFilms := SELECT(
		    Film.FilmID,
		    Film.Title,
		    Film.Rating,
	       ).
               FROM(Film).
	       WHERE(Film.Rating.EQ(enum.FilmRating.R)).
	       AsTable("rFilms")

// export column from sub-query
rFilmID := Film.FilmID.From(rRatingFilms)

// main-query
query := SELECT(
		Actor.AllColumns,
		FilmActor.AllColumns,
		rRatingFilms.AllColumns(),
	).
        FROM(
           rRatingFilms.
	     INNER_JOIN(FilmActor, FilmActor.FilmID.EQ(rFilmID)).
	     INNER_JOIN(Actor, Actor.ActorID.EQ(FilmActor.ActorID)
        ).
	ORDER_BY(rFilmID, Actor.ActorID)
```
Store result into desired destination:
```go
var dest []struct {
	model.Film

	Actors []model.Actor
}

err := query.Query(db, &dest)
```

