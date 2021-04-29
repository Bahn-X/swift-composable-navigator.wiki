# Navigator.DismissInvocation

Testing helper

``` swift
struct DismissInvocation: Hashable 
```

# Example

``` swift
 var invocations = [Navigator.DismissInvocation]()
 let expectectedInvocations = [
   Navigator.DismissInvocation(identifier: .id(expectedID))
 ]

 let sut = Navigator.mock(
   path: { self.path },
   dismiss: { id in
     invocations.append(.init(id: id))
   }
 )

 sut.dismiss(id: expectedID) // invoke code that invokes dismiss(id:)

 XCTAssertEqual(expectectedInvocations, invocations)
```

## Inheritance

`Hashable`

## Properties

### `identifier`

``` swift
let identifier: NavigationIdentifier
```
