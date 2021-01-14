# RuneError

Any general error that might occur when using the Rune ORM.

``` swift
public struct RuneError: Error
```

## Inheritance

`Error`

## Properties

### `message`

What went wrong.

``` swift
let message: String
```

### `notFound`

A `Model` wasn't found.

``` swift
let notFound
```

### `relationshipWasNil`

Couldn't unwrap a relationship that was expected to be nonnil.

``` swift
let relationshipWasNil
```

### `syncErrorNoId`

Couldn't sync a model; its id was nil.

``` swift
let syncErrorNoId
```

## Methods

### `syncErrorNoMatch(table:id:)`

Failed to sync a model; it didn't exist in the database.

``` swift
public static func syncErrorNoMatch<P: PrimaryKey>(table: String, id: P) -> RuneError
```
