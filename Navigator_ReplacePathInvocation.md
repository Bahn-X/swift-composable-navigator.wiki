# Navigator.ReplacePathInvocation

Testing helper

``` swift
struct ReplacePathInvocation: Hashable 
```

# Example

``` swift
 var invocations = [Navigator.ReplacePathInvocation]()
 let expectectedInvocations = [
   Navigator.ReplacePathInvocation(path: [testScreen.eraseToAnyScreen()])
 ]

 let sut = Navigator.mock(
   path: { self.path },
   replacePath: { path in
     invocations.append(.init(path: path))
   }
 )

 sut.replace(path: [testScreen.eraseToAnyScreen()]) // invoke code that invokes goBack(to:)

 XCTAssertEqual(expectectedInvocations, invocations)
```

## Inheritance

`Hashable`

## Properties

### `path`

``` swift
let path: [AnyScreen]
```
