# HTTPAuth.Bearer

The bearer auth of an Request. Corresponds to a header that
looks like `Authorization:​ Bearer <token>`.

``` swift
public struct Bearer
```

## Properties

### `token`

The token in the `Authorization` header value.
i.e. `Bearer <token>`.

``` swift
let token: String
```
