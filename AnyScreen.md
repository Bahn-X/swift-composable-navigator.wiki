# AnyScreen

Type-erased representation of `Screen` objects

``` swift
public struct AnyScreen: Hashable, Screen 
```

## Inheritance

`Hashable`, [`Screen`](./Screen)

## Initializers

### `init(_:)`

``` swift
public init<S: Screen>(_ route: S) 
```

## Properties

### `presentationStyle`

``` swift
public let presentationStyle: ScreenPresentationStyle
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
