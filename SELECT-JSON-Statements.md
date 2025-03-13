
## SELECT_JSON Statements

In some cases, performance issues can arise with SELECT statements. The issue is that number of rows tends to grow rapidly as more tables are joined, as result set is de-normalized and contains a lot of duplicate data. For a small number of rows (e.g., fewer than 1,000), this isn't a major concern. However, as the row count exceeds a certain threshold (e.g., more than 10,000), the performance impact becomes noticeable.

One way to avoid data duplication during the transfer between the SQL server and the web server is to encode query result as JSON first on the SQL server, and then return that JSON as a result. Instead of returning a large set of rows, the query now returns a single row with one column containing the entire result as JSON.

Depending of number of duplication and how close sql server and web server are, in some cases it is possible to achieve several-fold performance improvements over standard queries.

Jet provides built-in support for JSON result generation via two specialized statement types:
* SELECT_JSON_OBJ – returns a single JSON object.
* SELECT_JSON_ARR – returns a JSON array of objects

### SELECT_JSON_OBJ

SELECT_JSON_OBJ constructs a single JSON object from the selected columns.

Example:

```golang
stmt := SELECT_JSON_OBJ(Actor.AllColumns).
	FROM(Actor).
	WHERE(Actor.ActorID.EQ(Int32(2)))
```

The destination must be a pointer to a struct or a map[string]any:

```golang
var dest model.Actor

err := stmt.QueryContext(ctx, db, &dest)
```

### SELECT_JSON_ARR
SELECT_JSON_ARR constructs a JSON array of objects from the selected columns.

Example:
```golang
stmt := SELECT_JSON_ARR(Rental.AllColumns).
	FROM(Rental).
	WHERE(Rental.CustomerID.LT(Int(2))).
	ORDER_BY(Rental.StaffID.ASC())
```

The destination must be a pointer to a slice of structs (e.g., []model.Rental) or a slice of maps ([]map[string]any):

```golang
var dest []model.Rental

err := stmt.QueryContext(ctx, db, &dest)
```

>[!NOTE]
> SELECT_JSON statements support the same clauses as regular SELECT statements, making them easily interchangeable.

## Combining SELECT_JSON

### Creating Complex JSON Objects with multiple SELECT_JSON statements

SELECT_JSON statements can be combined to create more complex JSON objects.

```golang
	stmt := SELECT_JSON_OBJ(
		Customer.AllColumns,

		SELECT_JSON_ARR(Rental.AllColumns).
			FROM(Rental).
			WHERE(Rental.CustomerID.EQ(Customer.CustomerID)).
			ORDER_BY(Rental.RentalID).
			OFFSET(1).AS("Rentals"),
	).FROM(
		Customer,
	).WHERE(
		Customer.ID.EQ(Int32(11))
	)

	var dest struct {
		model.Customer

		Rentals []model.Rental
	}

	err := stmt.QueryContext(ctx, db, &dest)
```

Note that nested SELECT_JSON statement is effectively LEFT_JOIN. In this example, the nested `SELECT_JSON` statement is effectively performing a `LEFT JOIN` between `Customer` and `Rental`, even though no explicit `LEFT JOIN` clause is used.

Each nested SELECT_JSON used as a projection must have an alias(or the query will panic), which will serve as the key in the resulting JSON object. The alias must match the corresponding struct field name.

> [!NOTE]  
> There is no limitation on how deeply SELECT_JSON statements can be nested.


### Combining SELECT_JSON with Other Statements (SELECT, INSERT, UPDATE, DELETE)

SELECT_JSON statements can also be combined with other SQL statements to return hybrid results. For example, the following query returns the `Rentals` as a JSON array while returning the `Customer` as a regular result set.

```golang
	stmt := SELECT(
		Customer.AllColumns,

		SELECT_JSON_ARR(Rental.AllColumns).
			FROM(Rental).
			WHERE(Rental.CustomerID.EQ(Customer.CustomerID)).
			ORDER_BY(Rental.RentalID).
			OFFSET(1).AS("Rentals"),
	).FROM(
		Customer,
	).WHERE(
		Customer.ID.EQ(Int32(11))
	)

	var dest struct {
		model.Customer

		Rentals []model.Rental `json_column:"Rentals"`   // !! json_column tag is mandatory
	}

	err := stmt.QueryContext(ctx, db, &dest)
```

In this case, the query may return multiple rows, one of which contains a JSON column named Rentals. To ensure proper handling of the JSON column in the query result, the corresponding struct field must be tagged with the `json_column` tag.


### Raw JSON

In cases where no further processing is required on the retrieved JSON data, it is possible to skip unmarshaling completely and directly forward the JSON to the client. This could provide an additional minor performance boost.  

To achieve this, we first need to wrap the SELECT_JSON query with a regular SELECT statement so that it can be properly scanned by QRM.

Example (using the query from above):
```golang
	stmt := SELECT(           // !! SELECT statement
		SELECT_JSON_OBJ(
			Customer.AllColumns,

			SELECT_JSON_ARR(Rental.AllColumns).
				FROM(Rental).
				WHERE(Rental.CustomerID.EQ(Customer.CustomerID)).
				ORDER_BY(Rental.RentalID).
				OFFSET(1).AS("Rentals"),
		).FROM(
			Customer,
		).WHERE(
			Customer.ID.EQ(Int32(11))
		).AS("raw_json"),              // !! json column alias
	)       

	var dest struct {
		RawJson []byte
	}

	err := stmt.Query(db, &dest)


	w http.ResponseWriter

	w.Header().Set("Content-Type", "application/json")
	w.WriteHeader(http.StatusOK)
	w.Write(dest.RawJson)
```

In this approach, the query returns the raw JSON data as a `[]byte`, which is then directly written to the HTTP response, bypassing the need for unmarshalling. 
The generated JSON is encoded in accordance with RFC 7159 and follows the format used by the standard library's encoding/json package.

### Custom JSON Unmarshaler

By default, the `SELECT_JSON` Query method unmarshals results using the `json.Unmarshal` function from the standard `encoding/json` package. It is possible to replace standard library with a different more performant library.  

For example, to use the github.com/bytedance/sonic library for JSON unmarshaling, you can configure it during application initialization as follows:

```golang
qrm.GlobalConfig.JsonUnmarshalFunc = sonic.Unamrshal
```
This will replace the standard library's unmarshaling function with `Unamrshal` function from the sonic libarary.