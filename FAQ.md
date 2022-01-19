## How to execute jet statement in SQL transaction?

```go
tx, err := db.Begin()
...
stmt := SELECT(...)
...
var dest Dest
err = stmt.QueryContext(ctx, tx, &dest) // or stmt.Query(tx, &dest)
// or
res, err := stmt.ExecContext(ctx, tx) // or stmt.Exec(tx)
...
tx.Commit()

```
More information on the execution of the statement can be found [here](https://github.com/go-jet/jet/wiki/Statements#executing-statements).


## How to construct dynamic projection list?

```go
var request struct {
	ColumnsToSelect []string
	ShowFullName    bool
}
// ...

projectionList := ProjectionList{}

for _, columnName := range request.ColumnsToSelect {
	switch columnName {
	case Customer.CustomerID.Name():
		projectionList = append(projectionList, Customer.CustomerID)
	case Customer.Email.Name():
		projectionList = append(projectionList, Customer.Email)
	case Customer.CreateDate.Name():
		projectionList = append(projectionList, Customer.CreateDate)
	}
}

if request.ShowFullName {
	projectionList = append(projectionList, Customer.FirstName.CONCAT(Customer.LastName))
}

stmt := SELECT(projectionList).
	FROM(Customer).
	LIMIT(3)
```

## How to construct dynamic condition?

```go
var request struct {
	CustomerID *int64
	Email      *string
	Active     *bool
}

// ....

condition := Bool(true)

if request.CustomerID != nil {
	condition = condition.AND(Customer.CustomerID.EQ(Int(*request.CustomerID)))
}
if request.Email != nil {
	condition = condition.AND(Customer.Email.EQ(String(*request.Email)))
}
if request.Active != nil {
	condition = condition.AND(Customer.Activebool.EQ(Bool(*request.Active)))
}

stmt := SELECT(Customer.AllColumns).
	FROM(Customer).
	WHERE(condition)
```

## How to use jet in multi-tenant environment?

```go    
	multiTenant1 :=SELECT(Artist.AllColumns).
		FROM(Artists)                    // default schema/database "chinook"
		ORDER_BY(Artist.ArtistId).
		LIMIT(10)

        Artist2 := Artist.FromSchema("chinook2") // the same generated SQL builder type used for different schema/database

	multiTenant2 := 
		SELECT(Artist2.AllColumns).
		FROM(Artist2).
		ORDER_BY(Artist2.ArtistId).
		LIMIT(10)
```

## How to work with exact decimal types?


Exact decimal types (`DECIMAL` and `NUMERIC`) are by default converted to `float64`. This can lead to loss of precision during query result mapping.
Currently it's not possible to customize generated model types. This feature will be added later.   
But it is possible to create custom model type, and even to combine custom with generated model types.

For instance:  
Assuming table name is `my_table`, and `my_table` has column `money` of the type `NUMERIC`. 

```go
type MoneyType int64  // or some other type 

func (m *MoneyType) Scan(value interface{}) error {   // value is string 
 ...  add implementation
}

func (m MoneyType) Value() (driver.Value, error) {
 ...  add implementation
}

type MyTable struct {
    model.MyTable
    Money MoneyType       // overwrite just Money field from model.MyTable
}
```

It is also possible to use some of the third party decimal libraries:

```go
import "github.com/shopspring/decimal"

type MyTable struct {
    model.MyTable
    Money decimal.Decimal  // overwrite just Money field from model.MyTable
}
```

New `MyTable` type can now be used in any place `model.MyTable` is used(as a `QueryContext` destination or as model for `INSERT` or `UPDATE`).