# ScreenPresentationStyle

Defines how a screen is presented

``` swift
public enum ScreenPresentationStyle: Hashable 
```

## Inheritance

`Hashable`

## Enumeration Cases

### `push`

The screen is presented as a push, analogous to `UINavigationController.pushViewController(_ vc:​)`

``` swift
case push
```

### `sheet`

The screen is presented as a sheet,  analogous to `UIViewController.present(vc:​, animated:​, completion:​)`

``` swift
case sheet(allowsPush: Bool = true)
```

If `allowsPush:` is set to false, the sheet content is not embedded in a `NavigationView` and therefore pushes do not work.
