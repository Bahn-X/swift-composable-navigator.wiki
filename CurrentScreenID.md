# CurrentScreenID

EnvironmentKey identifying the screen ID of the screen the view is embedded in

``` swift
public enum CurrentScreenID
```

## Inheritance

`EnvironmentKey`

## Properties

### `defaultValue`

The screen ID of the screen the view is embedded in

``` swift
let defaultValue: ScreenID
```

ComposableNavigator makes sure that this value is always filled with the correct value, as long as you embed your content in a `Root` view.

> 
