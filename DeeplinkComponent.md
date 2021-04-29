# DeeplinkComponent

First class representation of a URL path component

``` swift
public struct DeeplinkComponent: Hashable 
```

# Example

``` swift
// scheme://name?flag&value=123
DeeplinkComponent(
   name: "name",
   arguments: [
     "flag": .flag,
     "value": "123"
   ]
)
```

## Inheritance

`Hashable`

## Initializers

### `init?(url:)`

Initialise a deeplink component from a URL

``` swift
public init?(url: URL) 
```

### Example

``` swift
// scheme://name?flag&value=123
DeeplinkComponent(
   name: "name",
   arguments: [
     "flag": .flag,
     "value": "123"
   ]
)
```

### `init(name:arguments:)`

``` swift
public init(name: String, arguments: [String: Argument]? = nil) 
```

## Properties

### `name`

``` swift
public let name: String
```

### `arguments`

``` swift
public let arguments: [String: Argument]?
```
