# Navigator.DidAppearInvocation

Testing helper

``` swift
struct DidAppearInvocation: Hashable 
```

# Example

``` swift
 var invocations = [Navigator.DidAppearInvocation]()
 let expectectedInvocations = [
   Navigator.DidAppearInvocation(id: expectedID)
 ]

 let sut = Navigator.mock(
   path: { self.path },
   didAppear: { id in
     invocations.append(.init(id: id))
   }
 )

 sut.didAppear(id: expectedID) // invoke code that invokes dismissSuccessor(of:)

 XCTAssertEqual(expectectedInvocations, invocations)
```

## Inheritance

`Hashable`

## Properties

### `id`

``` swift
let id: ScreenID
```
