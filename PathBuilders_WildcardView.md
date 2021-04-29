# PathBuilders.WildcardView

Wildcard View replaces the current path element with the passed wildcard, when it appears.

``` swift
struct WildcardView<Content: View, Wildcard: Screen>: View 
```

> 

## Inheritance

`View`

## Properties

### `navigator`

``` swift
@Environment(\.navigator) var navigator
```

### `id`

``` swift
@Environment(\.currentScreenID) var id
```

### `wildcard`

``` swift
let wildcard: Wildcard
```

### `content`

``` swift
let content: Content
```

### `body`

``` swift
public var body: some View 
```
