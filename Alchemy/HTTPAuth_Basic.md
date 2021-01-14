# HTTPAuth.Basic

The basic auth of an Request. Corresponds to a header that
looks like
`Authorization:​ Basic <base64-encoded-username-password>`.

``` swift
public struct Basic
```

## Properties

### `username`

The username of this authorization. Comes before the colon
in the decoded `Authorization` header value i.e.
`Basic <username>:​<password>`.

``` swift
let username: String
```

### `password`

The password of this authorization. Comes before the colon
in the decoded `Authorization` header value i.e.
`Basic <username>:​<password>`.

``` swift
let password: String
```
