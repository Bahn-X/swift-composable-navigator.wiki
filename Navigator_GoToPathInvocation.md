# Navigator.GoToPathInvocation

Testing helper

``` swift
struct GoToPathInvocation: Hashable 
```

# Example

``` swift
var invocations = [Navigator.GoToPathInvocation]()
let expectectedInvocations = [
  Navigator.GoToPathInvocation(path: [testScreen.eraseToAnyScreen()], on: .screen(parent.eraseToAnyScreen()))
]

let navigator = Navigator.mock(
  path: { self.path },
  goToPath: { path, id in
    invocations.append(.init(path: path, id: id))
  }
)

sut.go(to: [testScreen.eraseToAnyScreen()], on: parent) // invoke code that invokes go(to path:, on id:)

XCTAssertEqual(expectectedInvocations, invocations)
```

## Inheritance

`Hashable`

## Properties

### `path`

``` swift
let path: [AnyScreen]
```

### `on`

``` swift
let on: NavigationIdentifier
```
