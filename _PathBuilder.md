# \_PathBuilder

Convenience type to define PathBuilders based on a build closure

``` swift
public struct _PathBuilder<Content: View>: PathBuilder 
```

## Inheritance

[`PathBuilder`](./PathBuilder)

## Initializers

### `init(_:)`

``` swift
public init(_ buildPathElement: @escaping (AnyScreen) -> Content?) 
```

## Methods

### `build(pathElement:)`

``` swift
public func build(pathElement: AnyScreen) -> Content? 
```
