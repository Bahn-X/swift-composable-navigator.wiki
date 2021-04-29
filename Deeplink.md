# Deeplink

First class representation of a deeplink based on URLs

``` swift
public struct Deeplink: Hashable 
```

## Inheritance

`Hashable`

## Initializers

### `init?(url:matching:)`

Initialise a deeplink from a URL, matching the passed Scheme

``` swift
public init?(url: URL, matching scheme: String) 
```

Typically used to parse deeplinks from URL scheme triggers

### Example

``` swift
// scheme://name?flag&value=123
let url = URL(string: "scheme://name?flag&value=123")!

let deeplink = Deeplink(
  url: url,
  matching: "scheme"
)

deeplink.components == [
  DeeplinkComponent(
    name: "name",
    arguments: [
      "flag": .flag,
      "value": "123"
    ]
  )
] // True
```

## Properties

### `components`

``` swift
public let components: [DeeplinkComponent]
```
