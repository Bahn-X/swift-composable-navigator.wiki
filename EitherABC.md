# EitherABC

An either type, representing up to 3 different view types

``` swift
public enum EitherABC<A: View, B: View, C: View>: View 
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

### `c`

``` swift
case c(C)
```

## Properties

### `body`

``` swift
public var body: some View 
```
