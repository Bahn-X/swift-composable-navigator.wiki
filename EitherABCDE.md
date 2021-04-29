# EitherABCDE

An either type, representing up to 5 different view types

``` swift
public enum EitherABCDE<A: View, B: View, C: View, D: View, E: View>: View 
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

### `e`

``` swift
case e(E)
```

## Properties

### `body`

``` swift
public var body: some View 
```
