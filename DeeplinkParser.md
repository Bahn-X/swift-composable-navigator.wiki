# DeeplinkParser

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

``` swift
let empty
```

## Methods

### `parse(_:)`

``` swift
public func parse(_ deeplink: Deeplink) -> [AnyScreen]?
```

### `anyOf(_:)`

``` swift
static func anyOf(_ parsers: [DeeplinkParser]) -> DeeplinkParser
```

### `anyOf(_:)`

``` swift
static func anyOf(_ parsers: DeeplinkParser) -> DeeplinkParser
```

### `prepending(path:to:)`

``` swift
static func prepending(path pathToEntrypoint: [AnyScreen], to parser: DeeplinkParser) -> DeeplinkParser
```
