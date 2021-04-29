# Screen

The Screen protocol is the underlying protocol for navigation path elements. Each navigation path element defines how it is presented.

``` swift
public protocol Screen: Hashable 
```

## Inheritance

`Hashable`

## Default Implementations

### `eraseToAnyScreen()`

Erase an instance of a concrete Screen type to AnyScreen

``` swift
func eraseToAnyScreen() -> AnyScreen 
```

## Requirements

### presentationStyle

``` swift
var presentationStyle: ScreenPresentationStyle 
```
