# DeeplinkParser

Convenience Type allowing to define DeeplinkParser based on a closure.

``` swift
public struct DeeplinkParser
```

## Initializers

### `init(parse:)`

``` swift
public init(parse: @escaping (Deeplink) -> [AnyScreen]?)
```

## Properties

### `empty`

Empty deeplink parses, not parsing any deeplink

``` swift
let empty
```

Can be used as a stub value

## Methods

### `parse(_:)`

Parses a Deeplink to a routing path

``` swift
public func parse(_ deeplink: Deeplink) -> [AnyScreen]?
```

#### Returns

If the DeepLinkParser is responsible for the passed deeplink, it returns the built routing path

### `anyOf(_:)`

Any of the listed deeplink parsers might take care of parsing the deeplink

``` swift
static func anyOf(_ parsers: [DeeplinkParser]) -> DeeplinkParser
```

### `anyOf(_:)`

Any of the listed deeplink parsers might take care of parsing the deeplink

``` swift
static func anyOf(_ parsers: DeeplinkParser) -> DeeplinkParser
```

### `prepending(path:to:)`

Allows you to prepend a routing path to the feature's entrypoint, given the underlying parses succeeds in parsing the deeplink

``` swift
static func prepending(path pathToEntrypoint: [AnyScreen], to parser: DeeplinkParser) -> DeeplinkParser
```

In bigger, modularly designed applications, features often have entrypoints. This Deeplink Parses allows you to navigate to the feature's entrypoint before the performing the navigation defined in the deeplink.
