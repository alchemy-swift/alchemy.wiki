# DatabaseConfig

The information needed to connect to a database.

``` swift
public struct DatabaseConfig
```

## Initializers

### `init(socket:database:username:password:)`

Initialize a database configuration with the relevant info.

``` swift
public init(socket: Socket, database: String, username: String, password: String)
```

#### Parameters

  - socket: The location of the database.
  - database: The name of the database to connect to.
  - username: The username to connect with.
  - password: The password to connect with.

## Properties

### `socket`

The socket where this database server is available.

``` swift
let socket: Socket
```

### `database`

The name of the database on the database server to connect to.

``` swift
let database: String
```

### `username`

The username to connect to the database with.

``` swift
let username: String
```

### `password`

The password to connect to the database with.

``` swift
let password: String
```
