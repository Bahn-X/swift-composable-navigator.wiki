# \_PathBuilder

Convenience type to define PathBuilders based on a build closure

``` swift
public struct _PathBuilder<Content: View>: PathBuilder
```

## Inheritance

[`PathBuilder`](./PathBuilder)

## Initializers

### `init(buildPath:)`

``` swift
public init(buildPath: @escaping (PathComponentUpdate) -> Content?)
```

## Methods

### `build(path:)`

``` swift
public func build(path: PathComponentUpdate) -> Content?
```
