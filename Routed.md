# Routed

Screen container view, taking care of push and sheet bindings.

``` swift
public struct Routed<Content: View, Successor: View>: View
```

## Inheritance

`View`

## Initializers

### `init(content:onAppear:next:)`

``` swift
public init(content: Content, onAppear: @escaping (Bool) -> Void, next: @escaping ([IdentifiedScreen]) -> Successor?)
```

## Properties

### `body`

``` swift
var body: some View
```
