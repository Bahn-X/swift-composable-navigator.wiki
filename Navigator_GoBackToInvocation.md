# Navigator.GoBackToInvocation

Testing helper

``` swift
struct GoBackToInvocation: Hashable 
```

# Example

``` swift
 var invocations = [Navigator.GoBackToInvocation]()
 let expectectedInvocations = [
   Navigator.GoBackToInvocation(id: .screen(parent.eraseToAnyScreen()))
 ]

 let sut = Navigator.mock(
   path: { self.path },
   goBack: { screen in
     invocations.append(.init(id: id))
   }
 )

 sut.goBack(to: parent) // invoke code that invokes goBack(to:)

 XCTAssertEqual(expectectedInvocations, invocations)
```

## Inheritance

`Hashable`

## Properties

### `to`

``` swift
let to: NavigationIdentifier
```
