# URLFormEncoder

Encodes `Encodable` instances to `application/x-www-form-urlencoded` data.

``` swift
public struct URLFormEncoder
```

``` 
print(user) /// User
let data = try URLFormEncoder().encode(user)
print(data) /// Data
```

URL-encoded forms are commonly used by websites to send form data via POST requests. This encoding is relatively
efficient for small amounts of data but must be percent-encoded.  `multipart/form-data` is more efficient for sending
large data blobs like files.

See [Mozilla's](https://developer.mozilla.org/en-US/docs/Web/HTTP/Methods/POST) docs for more information about
url-encoded forms.
NOTE: This implementation of the encoder does not support encoding booleans to "flags".

## Initializers

### `init(configuration:)`

Create a new `URLFormEncoder`.

``` swift
public init(configuration: Configuration = .init())
```

``` 
   ContentConfiguration.global.use(urlEncoder: URLFormEncoder(bracketsAsArray: true, flagsAsBool: true, arraySeparator: nil))
```

#### Parameters

  - configuration: Defines how encoding is done see `URLEncodedFormCodingConfig` for more information

## Methods

### `encode(_:)`

Encodes the supplied `Encodable` object to `Data`.

``` swift
public func encode<E>(_ encodable: E) throws -> String where E: Encodable
```

``` 
print(user) // User
let data = try URLFormEncoder().encode(user)
print(data) // "name=Vapor&age=3"
```

#### Parameters

  - encodable: Generic `Encodable` object (`E`) to encode.
  - configuration: Overwrides the  coding config for this encoding call.

#### Throws

Any error that may occur while attempting to encode the specified type.

#### Returns

Encoded `Data`
