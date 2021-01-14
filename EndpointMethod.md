# EndpointMethod

Represents the HTTP method, or verb, of a request. There are
static accessors for `GET`, `POST`, `PUT`, `PATCH`, and
`DELETE`, but any custom one can be made with the
public initializer.

``` swift
public struct EndpointMethod: Equatable
```

## Inheritance

`Equatable`

## Initializers

### `init(_:)`

Creates an `EndpointMethod` with the specified `String`.

``` swift
public init(_ rawValue: String)
```

#### Parameters

  - rawValue: The `String` of the method name.

## Properties

### `delete`

`DELETE` method.

``` swift
let delete
```

### `get`

`GET` method.

``` swift
let get
```

### `patch`

`PATCH` method.

``` swift
let patch
```

### `post`

`POST` method.

``` swift
let post
```

### `put`

`PUT` method.

``` swift
let put
```

### `rawValue`

The raw string value of this method.

``` swift
let rawValue: String
```
