Before you start, please use [README][MapsKitREADME] to learn how to integrate modules into your project.

## Navigation demo

Example with predefined route and preview mode enabled.
<p align="center"><img src="https://raw.githubusercontent.com/wiki/Sygic/sygic-maps-kit-ios/assets/nabigationDemo.gif" alt="Preview"></p>

It's possible to initiate and present empty navigation controller without route and start navigating after.
### Code
```swift
let navigation = SYMKNavigationViewController()
...
// obtain SYRoute from SYRouting
...
navigation.startNavigation(with route: SYRoute, preview: true)
```
Or initiate controller with existing `SYRoute` and navigation starts automatically.
### Code
```swift
let navigation = SYMKNavigationViewController(with: existingRoute)
```

### Sample
* [SOURCE CODE][DemoPreviewSource]


## Navigation from current location

Example tries to compute route from your current location to predefined destination in Rome and start navigating. In this case, preview mode is disabled.

### Sample
* [SOURCE CODE][CurrentLocationSource]


## Navigation instructions type

This sample interactively demonstrates all available instructions types. You can choose between simple direction or more complex signpost type or turn instructions off completely by selecting none.

<p align="center"><img src="https://raw.githubusercontent.com/wiki/Sygic/sygic-maps-kit-ios/assets/directions.gif" alt="Preview"></p>

### Code
```swift
let navigation = SYMKNavigationViewController()
navigation.instructionsType = .signpost
```
Instruction types
* .none
* .direction
* .signpost

### Sample
* [SOURCE CODE][InstructionsTypeSource]


## Custom infobar buttons

Example how to change predefined buttons inside infobar.
<p align="center"><img src="https://raw.githubusercontent.com/wiki/Sygic/sygic-maps-kit-ios/assets/infobarButtons.gif" alt="Preview"></p>

### Code
```swift
let superCustomButton = SYUIActionButton()
// any button customizations
...
let navigation = SYMKNavigationViewController()
navigation.leftInfobarButton = superCustomButton
```

### Sample
* [SOURCE CODE][InfobarButtonsSource]

[DemoPreviewSource]: <https://github.com/Sygic/sygic-maps-kit-ios/blob/develop/Example/SygicMapsKit/Navigation%20examples/NavigationExampleViewController.swift>
[CurrentLocationSource]: <https://github.com/Sygic/sygic-maps-kit-ios/blob/develop/Example/SygicMapsKit/Navigation%20examples/CurrentLocationNavigationExampleViewController.swift>
[InstructionsTypeSource]: <https://github.com/Sygic/sygic-maps-kit-ios/blob/develop/Example/SygicMapsKit/Navigation%20examples/NavigationSignpostsExampleViewController.swift>
[InfobarButtonsSource]: <https://github.com/Sygic/sygic-maps-kit-ios/blob/develop/Example/SygicMapsKit/Navigation%20examples/NavigationButtonsExampleViewController.swift>