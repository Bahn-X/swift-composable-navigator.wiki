# Navigator.GoToInvocation

Testing helper

``` swift
struct GoToInvocation: Hashable 
```

# Example

``` swift
var invocations = [Navigator.GoToInvocation]()
let expectectedInvocations = [
  Navigator.GoToInvocation(screen: testScreen.eraseToAnyScreen(), on: .screen(parent.eraseToAnyScreen()))
]

let navigator = Navigator.mock(
  path: { self.path },
  goTo: { screen, id in
    invocations.append(.init(screen: screen, on: id))
  }
)

navigator.go(to: testScreen, on: parent) // invoke code that invokes go(to:, on id:)

XCTAssertEqual(expectectedInvocations, invocations)
```

## Inheritance

`Hashable`

## Properties

### `screen`

``` swift
let screen: AnyScreen
```

### `on`

``` swift
let on: NavigationIdentifier
```
