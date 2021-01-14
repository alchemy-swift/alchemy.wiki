# MIMEType

An HTTP Media Type. It has a `value:​ String` appropriate for
putting into `Content-Type` headers.

``` swift
public struct MIMEType
```

## Initializers

### `init(_:)`

Create with a string.

``` swift
public init(_ value: String)
```

#### Parameters

  - value: The string of the MIME type.

### `init?(fileExtension:)`

Creates based off of a known file extension that can be mapped
to an appropriate `Content-Type` header value. Returns nil if
no MIME type is known.

``` swift
public init?(fileExtension: String)
```

The `.` in front of the file extension is optional.

Usage:

``` swift
let mt = MediaType(fileExtension: "html")!
print(mt.value) // "text/html"
```

#### Parameters

  - fileExtension: The file extension to look up a MIME type for.

## Properties

### `value`

The value of this MIME type, appropriate for `Content-Type`
headers.

``` swift
var value: String
```

### `bmp`

``` swift
let bmp
```

### `css`

``` swift
let css
```

### `csv`

``` swift
let csv
```

### `epub`

``` swift
let epub
```

### `gzip`

``` swift
let gzip
```

### `gif`

``` swift
let gif
```

### `html`

``` swift
let html
```

### `calendar`

``` swift
let calendar
```

### `jpeg`

``` swift
let jpeg
```

### `javascript`

``` swift
let javascript
```

### `json`

``` swift
let json
```

### `mid`

``` swift
let mid
```

### `mp3`

``` swift
let mp3
```

### `mpeg`

``` swift
let mpeg
```

### `octetStream`

``` swift
let octetStream
```

### `oga`

``` swift
let oga
```

### `ogv`

``` swift
let ogv
```

### `otf`

``` swift
let otf
```

### `pdf`

``` swift
let pdf
```

### `php`

``` swift
let php
```

### `plainText`

``` swift
let plainText
```

### `png`

``` swift
let png
```

### `rtf`

``` swift
let rtf
```

### `svg`

``` swift
let svg
```

### `tar`

``` swift
let tar
```

### `tiff`

``` swift
let tiff
```

### `ttf`

``` swift
let ttf
```

### `wav`

``` swift
let wav
```

### `xhtml`

``` swift
let xhtml
```

### `xml`

``` swift
let xml
```

### `zip`

``` swift
let zip
```
