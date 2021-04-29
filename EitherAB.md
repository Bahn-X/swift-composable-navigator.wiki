# EitherAB

An either type, representing up to 2 different view types

``` swift
public enum EitherAB<A: View, B: View>: View 
```

## Inheritance

`View`

## Enumeration Cases

### `a`

``` swift
case a(A)
```

### `b`

``` swift
case b(B)
```

## Properties

### `body`

``` swift
public var body: some View 
```
