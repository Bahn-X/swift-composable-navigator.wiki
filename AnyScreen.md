# AnyScreen

Type-erased representation of `Screen` objects

``` swift
public struct AnyScreen: Hashable
```

## Inheritance

`Hashable`

## Initializers

### `init(_:)`

``` swift
public init<S: Screen>(_ route: S)
```

## Methods

### `unwrap()`

``` swift
public func unwrap<S: Screen>() -> S?
```

### `` `is`(_:) ``

``` swift
public func `is`<S: Screen>(_ screenType: S.Type) -> Bool
```
