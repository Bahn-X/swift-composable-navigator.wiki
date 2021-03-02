# Navigator.Datasource

Observable Object exposing navigation path changes

``` swift
class Datasource: ObservableObject
```

## Inheritance

`ObservableObject`

## Initializers

### `init(path:screenID:)`

``` swift
init(path: [IdentifiedScreen], screenID: @escaping () -> ScreenID = ScreenID.init)
```

### `init(root:screenID:)`

Initialise a data source given a root screen.

``` swift
convenience init<S: Screen>(root: S, screenID: @escaping () -> ScreenID = ScreenID.init)
```

#### Parameters

  - root: The application's root screen
  - screenID: Closure used to initialise `ScreenID`s for new navigation path elements

### `init(root:screenID:)`

Initialise a data source given a root screen.

``` swift
convenience init(root: AnyScreen, screenID: @escaping () -> ScreenID = ScreenID.init)
```

#### Parameters

  - root: The application's root screen
  - screenID: Closure used to initialise `ScreenID`s for new navigation path elements

### `init(path:screenID:)`

Initialise a data source given a navigation path.

``` swift
convenience init(path: [AnyScreen], screenID: @escaping () -> ScreenID = ScreenID.init)
```

#### Parameters

  - path: The navigation path built on Root view appear
  - screenID: Closure used to initialise `ScreenID`s for new navigation path elements

## Properties

### `path`

``` swift
var path: PathUpdate
```

### `screenID`

``` swift
let screenID: () -> ScreenID
```

## Methods

### `go(to:on:)`

``` swift
func go(to successor: AnyScreen, on id: ScreenID)
```

### `go(to:on:)`

``` swift
func go(to newPath: [AnyScreen], on id: ScreenID)
```

### `goBack(to:)`

``` swift
func goBack(to id: ScreenID)
```

### `replace(path:)`

``` swift
func replace(path: [AnyScreen])
```

### `dismiss(id:)`

``` swift
func dismiss(id: ScreenID)
```

### `dismissSuccessor(of:)`

``` swift
func dismissSuccessor(of id: ScreenID)
```

### `replaceContent(of:with:)`

``` swift
func replaceContent(of id: ScreenID, with newContent: AnyScreen)
```

### `replace(screen:with:)`

``` swift
func replace(screen: AnyScreen, with newContent: AnyScreen)
```

### `didAppear(id:)`

``` swift
func didAppear(id: ScreenID)
```

### `update(path:)`

``` swift
private func update(path newValue: [IdentifiedScreen])
```
