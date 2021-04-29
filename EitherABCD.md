# EitherABCD

An either type, representing up to 4 different view types

``` swift
public enum EitherABCD<A: View, B: View, C: View, D: View>: View 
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

### `d`

``` swift
case d(D)
```

## Properties

### `body`

``` swift
public var body: some View 
```
