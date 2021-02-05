# DeeplinkComponent

``` swift
public struct DeeplinkComponent: Hashable
```

## Inheritance

`Hashable`

## Initializers

### `init?(url:)`

``` swift
public init?(url: URL)
```

### `init(name:queryItems:)`

``` swift
public init(name: String, queryItems: [String: Argument]? = nil)
```

## Properties

### `name`

``` swift
let name: String
```

### `arguments`

``` swift
let arguments: [String: Argument]?
```
