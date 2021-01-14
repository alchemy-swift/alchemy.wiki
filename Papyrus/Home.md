# Types

  - [Empty](/Empty):
    Represents an Empty request or response on an `Endpoint`.
  - [RequestComponents](/RequestComponents):
    Represents the components needed to make an HTTP request.
  - [ArrayEncoding](/ArrayEncoding):
    Configures how `Array` parameters are encoded.
  - [BoolEncoding](/BoolEncoding):
    Configures how `Bool` parameters are encoded.
  - [URLFormEncoder](/URLFormEncoder):
    Encodes `Encodable` instances to `application/x-www-form-urlencoded` data.
  - [URLFormEncoder.Configuration](/URLFormEncoder_Configuration):
    Used to capture URLForm Coding Configuration used for encoding.
  - [URLFormEncoder.Configuration.ArrayEncoding](/URLFormEncoder_Configuration_ArrayEncoding):
    Supported array encodings.
  - [URLFormEncoder.Configuration.DateEncodingStrategy](/URLFormEncoder_Configuration_DateEncodingStrategy):
    Supported date formats
  - [Endpoint](/Endpoint):
    `Endpoint` is an abstraction around making REST requests. It
    includes a `Request` type, representing the data needed to
    make the request, and a `Response` type, representing the
    expected response from the server.
  - [BodyEncoding](/BodyEncoding):
    Indicates the type of a request's body. The content type affects
    how and where the content is encoded.
  - [EndpointGroup](/EndpointGroup):
    An `EndpointGroup` represents a collection of endpoints from the
    same host.
  - [EndpointMethod](/EndpointMethod):
    Represents the HTTP method, or verb, of a request. There are
    static accessors for `GET`, `POST`, `PUT`, `PATCH`, and
    `DELETE`, but any custom one can be made with the
    public initializer.
  - [PapyrusError](/PapyrusError):
    A Papyrus related error.
  - [PapyrusValidationError](/PapyrusValidationError):
    An error related to decoding a type from a `DecodableRequest`.
  - [CUSTOM](/CUSTOM):
    Represents an `Endpoint` with a custom HTTP method.
  - [DELETE](/DELETE):
    Represents a DELETE `Endpoint`.
  - [GET](/GET):
    Represents a GET `Endpoint`.
  - [PATCH](/PATCH):
    Represents a PATCH `Endpoint`.
  - [POST](/POST):
    Represents a POST `Endpoint`.
  - [PUT](/PUT):
    Represents a PUT `Endpoint`.
  - [AnyEncodable](/AnyEncodable):
    An erased `Encodable`.
  - [Body](/Body)
  - [Header](/Header)
  - [Path](/Path)
  - [URLQuery](/URLQuery)

# Protocols

  - [DecodableRequest](/DecodableRequest):
    A type from which a `RequestAllowed` can be decoded. Conform your
    server's Request type to this for easy validation against a
    `RequestAllowed` type.
  - [EndpointRequest](/EndpointRequest):
    A type that can be the `Request` type of an `Endpoint`.
  - [AnyBody](/AnyBody):
    A type erased body of a request.
