# NavigationNode

Screen container view, taking care of push and sheet bindings.

``` swift
public struct NavigationNode<Content: View, Successor: View>: View
```

## Inheritance

`View`

## Initializers

### `init(content:onAppear:buildSuccessor:)`

``` swift
public init(content: Content, onAppear: @escaping (Bool) -> Void, buildSuccessor: @escaping (PathComponentUpdate) -> Successor?)
```

## Properties

### `body`

``` swift
var body: some View
```
