# Inject

Provides a convenient `@propertyWrapper` for injecting services to
a type. By default, resolves services from the global container
(`Container.global`) but if the enclosing type conforms to
`Containerized` services are resolved from
`EnclosingType.container`.

``` swift
@propertyWrapper public class Inject<Service>
```

## Initializers

### `init()`

Create the property wrapper with no identifier.

``` swift
public init()
```

### `init(_:)`

Create the property wrapper with an identifier.

``` swift
public init<H: Hashable>(_ identifier: H)
```

#### Parameters

  - identifier: The identifier of the service to load.

## Properties

### `wrappedValue`

An instance of the service this property wrapper is injecting.

``` swift
var wrappedValue: Service
```
