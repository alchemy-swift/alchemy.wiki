# CORSMiddleware.AllowOriginSetting

Option for the allow origin header in responses for CORS
requests.

``` swift
public enum AllowOriginSetting
```

  - none: Disallows any origin.

  - originBased: Uses value of the origin header in the request.

  - all: Uses wildcard to allow any origin.

  - any: A list of allowable origins.

  - custom: Uses custom string provided as an associated value.

## Enumeration Cases

### `none`

Disallow any origin.

``` swift
case none
```

### `originBased`

Uses value of the origin header in the request.

``` swift
case originBased
```

### `all`

Uses wildcard to allow any origin.

``` swift
case all
```

### `any`

A list of allowable origins.

``` swift
case any(: [String])
```

### `custom`

Uses custom string provided as an associated value.

``` swift
case custom(: String)
```

## Methods

### `header(forRequest:)`

Creates the header string depending on the case of self.

``` swift
public func header(forRequest req: Request) -> String
```

#### Parameters

  - request: Request for which the allow origin header should be created.

#### Returns

Header string to be used in response for allowed origin.
