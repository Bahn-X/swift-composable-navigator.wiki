# Navigator.ReplaceScreenInvocation

Testing helper

``` swift
struct ReplaceScreenInvocation: Hashable 
```

# Example

``` swift
 var invocations = [Navigator.ReplaceScreenInvocation]()
 let expectectedInvocations = [
   Navigator.ReplaceScreenInvocation(
    oldContent: oldContent.eraseToAnyScreen(),
    newContent: expectedContent.eraseToAnyScreen()
   )
 ]

 let sut = Navigator.mock(
   path: { self.path },
   didAppear: { id in
     invocations.append(.init(id: id))
   }
 )

 sut.replace(screen: oldContent, with: expectedContent) // invoke code that invokes dismissSuccessor(of:)

 XCTAssertEqual(expectectedInvocations, invocations)
```

## Inheritance

`Hashable`

## Properties

### `oldContent`

``` swift
let oldContent: AnyScreen
```

### `newContent`

``` swift
let newContent: AnyScreen
```
