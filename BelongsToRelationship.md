# BelongsToRelationship

``` swift
@propertyWrapper public final class BelongsToRelationship<Child: Model, Parent: ModelMaybeOptional>: AnyBelongsTo, Codable, Relationship
```

## Inheritance

`AnyBelongsTo`, `Codable`, `ExpressibleByNilLiteral`, [`Relationship`](/Relationship)

## Nested Type Aliases

### `From`

``` swift
public typealias From = Child
```

### `To`

``` swift
public typealias To = Parent
```

## Initializers

### `init(_:)`

Initialize this relationship with an `Identifier` of the
`Parent` type.

``` swift
public init(_ parentID: Parent.Value.Identifier)
```

#### Parameters

  - parentID: the identifier of the `Parent` to which this child belongs.

### `init(_:)`

Initialize this relationship with an instance of `Parent`.

``` swift
public init(_ parent: Parent.Value)
```

#### Parameters

  - parent: The `Parent` object to which this child belongs.

### `init(from:)`

``` swift
public init(from decoder: Decoder) throws
```

## Properties

### `id`

The identifier of this relationship's parent.

``` swift
var id: Parent.Value.Identifier!
```

### `wrappedValue`

The related `Model` object. Accessing this will `fatalError`
if the relationship is not already loaded via eager loading
or set manually.

``` swift
var wrappedValue: Parent
```

### `projectedValue`

The projected value of this property wrapper is itself. Used
for when a reference to the *relationship* type is needed,
such as during eager loads.

``` swift
var projectedValue: Child.BelongsTo<Parent>
```

## Methods

### `loadRelationships(for:query:into:)`

``` swift
public func loadRelationships(for from: [Child], query nestedQuery: @escaping (ModelQuery<Parent.Value>) -> ModelQuery<Parent.Value>, into eagerLoadKeyPath: KeyPath<Child, Child.BelongsTo<Parent>>) -> EventLoopFuture<[Child]>
```

### `encode(to:)`

``` swift
public func encode(to encoder: Encoder) throws
```
