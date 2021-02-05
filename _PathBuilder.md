# \_PathBuilder

``` swift
public struct _PathBuilder<Content: View>: PathBuilder
```

## Inheritance

[`PathBuilder`](./PathBuilder)

## Initializers

### `init(buildPath:)`

``` swift
public init(buildPath: @escaping ([IdentifiedScreen]) -> Content?)
```

## Methods

### `build(path:)`

``` swift
public func build(path: [IdentifiedScreen]) -> Content?
```
