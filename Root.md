# Root

Root View of any ComposableNavigator driven application

``` swift
public struct Root<Builder: PathBuilder>: View
```

Embeds the content in a `NavigationView` and builds the routing path, whenever it changes.

## Usage

``` swift
import ComposableNavigator
import SwiftUI

let appBuilder: PathBuilder = PathBuilders.screen(
  HomeScreen.self,
  content: { HomeView(...) },
  nesting: PathBuilders.anyOf(
    DetailScreen.builder(...),
    SettingsScreen.builder(...)
 )
)

@main
struct ExampleApp: App {
  let dataSource = Navigator.Datasource(root: HomeScreen())

  var body: some Scene {
    WindowGroup {
      Root(
       dataSource: dataSource,
       pathBuilder: appBuilder
     )
    }
  }
}
```

## Inheritance

`View`

## Initializers

### `init(dataSource:navigator:pathBuilder:)`

``` swift
public init(dataSource: Navigator.Datasource, navigator: Navigator, pathBuilder: Builder)
```

### `init(dataSource:pathBuilder:)`

``` swift
init(dataSource: Navigator.Datasource, pathBuilder: Builder)
```

## Properties

### `body`

``` swift
var body: some View
```

## Methods

### `debug()`

Enable  logging function calls to the Navigator object and path changes.

``` swift
func debug() -> Root
```
