# PathUpdate

``` swift
public struct PathUpdate: Equatable
```

## Inheritance

`Equatable`

## Properties

### `previous`

``` swift
let previous: [IdentifiedScreen]
```

### `current`

``` swift
let current: [IdentifiedScreen]
```

## Methods

### `component(for:)`

``` swift
public func component(for id: ScreenID) -> PathComponentUpdate
```

### `successor(of:)`

``` swift
public func successor(of id: ScreenID) -> PathComponentUpdate
```
