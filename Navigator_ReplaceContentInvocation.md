# Navigator.ReplaceContentInvocation

Testing helper

``` swift
struct ReplaceContentInvocation: Hashable 
```

# Example

``` swift
 var invocations = [Navigator.ReplaceContentInvocation]()
 let expectectedInvocations = [
   Navigator.ReplaceContentInvocation(
    id: expectedID,
    newContent: expectedContent.eraseToAnyScreen()
   )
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

### `newContent`

``` swift
let newContent: AnyScreen
```
