# AnyPathBuilder

An erased path builder that erases the underlying Content to AnyView

``` swift
public struct AnyPathBuilder: PathBuilder 
```

## Inheritance

[`PathBuilder`](./PathBuilder)

## Initializers

### `init(erasing:)`

Erases the passed PathBuilder's Content to AnyView, if it builds the passed PathElement

``` swift
public init<Erased: PathBuilder>(erasing: Erased) 
```

## Methods

### `build(pathElement:)`

``` swift
public func build(pathElement: AnyScreen) -> AnyView? 
```
