# IdentifiedScreen

An identified representation of a `Screen` in a navigation path

``` swift
public struct IdentifiedScreen: Hashable, Identifiable 
```

## Inheritance

`Hashable`, `Identifiable`

## Initializers

### `init(id:content:hasAppeared:)`

``` swift
public init(id: ScreenID, content: AnyScreen, hasAppeared: Bool) 
```

### `init(id:content:hasAppeared:)`

``` swift
public init<S: Screen>(id: ScreenID, content: S, hasAppeared: Bool) 
```

## Properties

### `id`

``` swift
public let id: ScreenID
```

### `content`

``` swift
public let content: AnyScreen
```

### `hasAppeared`

``` swift
public var hasAppeared: Bool
```
