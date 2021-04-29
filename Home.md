# Types

  - [Navigator.Datasource](./Navigator_Datasource):
    Observable Object exposing navigation path changes
  - [DeeplinkComponent.Argument](./DeeplinkComponent_Argument)
  - [NavigationTreeBuilder](./NavigationTreeBuilder)
  - [NavigationTreeBuilder](./NavigationTreeBuilder)
  - [Navigator.NavigationIdentifier](./Navigator_NavigationIdentifier)
  - [NavigatorKey](./NavigatorKey):
    EnvironmentKey identifying the `Navigator` allowing navigation path mutations
  - [TreatSheetDismissAsAppearInPresenterKey](./TreatSheetDismissAsAppearInPresenterKey):
    EnvironmentKey used to pass down treatSheetDismissAsAppearInPresenter down the view hierarchy
  - [EitherAB](./EitherAB):
    An either type, representing up to 2 different view types
  - [EitherABC](./EitherABC):
    An either type, representing up to 3 different view types
  - [EitherABCD](./EitherABCD):
    An either type, representing up to 4 different view types
  - [EitherABCDE](./EitherABCDE):
    An either type, representing up to 5 different view types
  - [EitherABCDEF](./EitherABCDEF):
    An either type, representing up to 6 different view types
  - [EitherABCDEFG](./EitherABCDEFG):
    An either type, representing up to 7 different view types
  - [EitherABCDEFGH](./EitherABCDEFGH):
    An either type, representing up to 8 different view types
  - [EitherABCDEFGHI](./EitherABCDEFGHI):
    An either type, representing up to 9 different view types
  - [EitherABCDEFGHIJ](./EitherABCDEFGHIJ):
    An either type, representing up to 10 different view types
  - [PathBuilders](./PathBuilders):
    Namespace enum for all available PathBuilders
  - [ScreenPresentationStyle](./ScreenPresentationStyle):
    Defines how a screen is presented
  - [Deeplink](./Deeplink):
    First class representation of a deeplink based on URLs
  - [DeeplinkComponent](./DeeplinkComponent):
    First class representation of a URL path component
  - [DeeplinkHandler](./DeeplinkHandler):
    Handles deeplinks by building the navigation path based on a deeplink and replacing the current navigation path
  - [DeeplinkParser](./DeeplinkParser):
    `DeeplinkParser`s parse navigation paths from `Deeplink`s.
  - [Navigator.GoToInvocation](./Navigator_GoToInvocation):
    Testing helper
  - [Navigator.GoToPathInvocation](./Navigator_GoToPathInvocation):
    Testing helper
  - [Navigator.ReplacePathInvocation](./Navigator_ReplacePathInvocation):
    Testing helper
  - [Navigator.GoBackToInvocation](./Navigator_GoBackToInvocation):
    Testing helper
  - [Navigator.DismissInvocation](./Navigator_DismissInvocation):
    Testing helper
  - [Navigator.ReplaceScreenInvocation](./Navigator_ReplaceScreenInvocation):
    Testing helper
  - [Navigator.ReplaceContentInvocation](./Navigator_ReplaceContentInvocation):
    Testing helper
  - [Navigator.DidAppearInvocation](./Navigator_DidAppearInvocation):
    Testing helper
  - [Navigator](./Navigator):
    Facade type erasing the type of the underlying datasource
  - [PathComponentUpdate](./PathComponentUpdate)
  - [PathUpdate](./PathUpdate)
  - [NavigationNode](./NavigationNode):
    Screen container view, taking care of push and sheet bindings.
  - [PathBuilders.EmptyBuilder](./PathBuilders_EmptyBuilder)
  - [AnyPathBuilder](./AnyPathBuilder):
    An erased path builder that erases the underlying Content to AnyView
  - [OnDismissView](./OnDismissView)
  - [PathBuilders.WildcardView](./PathBuilders_WildcardView):
    Wildcard View replaces the current path element with the passed wildcard, when it appears.
  - [\_PathBuilder](./_PathBuilder):
    Convenience type to define PathBuilders based on a build closure
  - [Root](./Root):
    Root View of any ComposableNavigator driven application
  - [AnyScreen](./AnyScreen):
    Type-erased representation of `Screen` objects
  - [IdentifiedScreen](./IdentifiedScreen):
    An identified representation of a `Screen` in a navigation path

# Protocols

  - [NavigationTree](./NavigationTree):
    `NavigationTree`s define all valid navigation paths in an application
  - [PathBuilder](./PathBuilder):
    PathBuilders define how a navigation path is built into a view hierarchy
  - [Screen](./Screen):
    The Screen protocol is the underlying protocol for navigation path elements. Each navigation path element defines how it is presented.

# Global Typealiases

  - [ScreenID](./ScreenID):
    A unique identifier for Screens

# Extensions

  - [EnvironmentValues](./EnvironmentValues)
  - [ScreenID](./ScreenID)
