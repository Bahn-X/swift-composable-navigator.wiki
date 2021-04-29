# Extensions on EnvironmentValues

## Properties

### `navigator`

The `Navigator` allowing navigation path mutations

``` swift
var navigator: Navigator 
```

Can be used to directly navigate from a Vanilla SwiftUI.

``` swift
struct RootView: View {
  @Environment(\.navigator) var navigator: Navigator
  @Environment(\.currentScreenID) var screenID: ScreenID

  var body: some View {
   Button(
     action: { navigator.go(to: DetailScreen(), on: screenID) },
     label: Text("Go to DetailScreen")
  }
}
```

### `treatSheetDismissAsAppearInPresenter`

`viewAppeared(animated:​)` is not called in SwiftUI and UIKit when a ViewController dismisses a sheet. This environment value allows you to override this behaviour.

``` swift
var treatSheetDismissAsAppearInPresenter: Bool 
```

Use `.environment(\.treatSheetDismissAsAppearInPresenter, true)` on your Root view to get onAppear events for sheet dismissals.

**Example**

``` swift
 Root(
   dataSource: dataSource,
   pathBuilder: pathBuilder
 )
 .environment(\.treatSheetDismissAsAppearInPresenter, true)
```

### `parentScreenID`

The `ScreenID` of the screen preceding the screen the view is embedded in

``` swift
var parentScreenID: ScreenID? 
```

### `currentScreenID`

The `ScreenID` of the screen the view is embedded in

``` swift
var currentScreenID: ScreenID 
```

### `parentScreen`

The `Screen` preceding the screen the view is embedded in

``` swift
var parentScreen: AnyScreen? 
```

### `currentScreen`

The `Screen` the view is embedded in

``` swift
var currentScreen: AnyScreen 
```
