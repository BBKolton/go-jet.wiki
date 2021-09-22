### How to execute jet statement in SQL transaction?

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


### How to construct dynamic projection list?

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

### How to construct dynamic condition?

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