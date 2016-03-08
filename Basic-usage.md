## Connecting to a database
Each library conforming to `SQL` implements its own method of connecting. In PostgreSQL it looks like this

```swift
let connection = Connection(host: "localhost", databaseName: "my_database")
```

Each driver should have a `Connection` constructor you can use to provide connection details.

## Opening and closing a connection

Opening a connection is easy.

```swift
try connection.open()
```

Closing is usually not needed, as the connection will close automatically when there are no references to the connection class. You can, however, do it manually.

```swift
connection.close()
```


## Executing raw queries
You can run queries simply by passing a `String` to the connections `execute` method.

```swift
try connection.execute("SELECT * FROM artists")
```

You can pass parameters to protect your queries from [SQL injection](https://en.wikipedia.org/wiki/SQL_injection).

```swift
try connection.execute("SELECT * FROM artists where id = %@", parameters: 1)
```

## Getting values from results

When executing queries, using the  `execute` method, you will receive a `Result` object for your specific driver.
The `Result` object is a `CollectionType` that may or may not contain generator elements of `Row`.

```swift
for row in try connection.execute("SELECT * FROM artists") {
    let name: String = try row.value("name")
    let data = try row.data("name")
}
```