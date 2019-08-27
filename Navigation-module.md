Before you start, please use [README][MapsKitREADME] to learn how to integrate modules into your project.

## Navigation demo

Example with predefined route and preview mode enabled.

<p align="center"><img src="https://github.com/Sygic/sygic-maps-kit-ios/raw/develop/Assets/wiki/BrowseMap_default.gif" alt="Browse Map - Default"></p>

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
* [SOURCE CODE][TapHandlingSource]

## Browse Map - Skins

In this sample, you can see custom color palettes and custom fonts for UI elements. You can set skin for map also.

<p align="center"><img src="https://github.com/Sygic/sygic-maps-kit-ios/raw/develop/Assets/wiki/BrowseMap_skins.gif" alt="Browse Map - Skins"></p>

### Code
```swift
SYUIColorSchemeManager.shared.currentColorPalette = CustomColorPallete()
SYUIFontManager.shared.currentFontFamily = CustomFont()

let browseMap = SYMKBrowseMapViewController()
browseMap.mapSkin = .night
```

### Sample
* [SOURCE CODE][SkinsSource]

## Browse Map - Markers

This sample allows you to add own Marker(s) to the map.

<p align="center"><img src="https://github.com/Sygic/sygic-maps-kit-ios/raw/develop/Assets/wiki/BrowseMap_markers.gif" alt="Browse Map - Markers"></p>

### Code
```swift
let browseMap = SYMKBrowseMapViewController()
browseMap.mapSelectionMode = .markers
browseMap.customMarkers = customMarkers()

func customMarkers() -> [SYMKMapPin] {
    let pin1 = SYMKMapPin(coordinate: SYGeoCoordinate(latitude: 48.147128, longitude: 17.103641)!, icon: SYUIIcon.android, color: .green)!
    let pin2 = SYMKMapPin(coordinate: SYGeoCoordinate(latitude: 48.147128, longitude: 17.104651)!, icon: SYUIIcon.sygic, color: .red)!
    return [pin1, pin2]
}
```

### Sample
* [SOURCE CODE][MarkersSource]

## Browse Map - Selection Modes

This sample interactively demonstrates all available map selection modes. It means, what type of object is possible to tap on.

<p align="center"><img src="https://github.com/Sygic/sygic-maps-kit-ios/raw/develop/Assets/wiki/BrowseMap_selections.gif" alt="Browse Map - Selection Modes"></p>

### Code
```swift
let browseMap = SYMKBrowseMapViewController()
browseMap.mapSelectionMode = .all
```
Selection Modes
* .none
* .markers
* .all

### Sample
* [SOURCE CODE][SelectionsSource]



[MapsKitREADME]: <https://github.com/Sygic/sygic-maps-kit-ios/tree/develop>
[TapHandlingSource]: <https://github.com/Sygic/sygic-maps-kit-ios/blob/develop/Example/SygicMapsKit/Browse%20examples/TapHandling.swift>
[AnnotationSource]: <https://github.com/Sygic/sygic-maps-kit-ios/blob/develop/Example/SygicMapsKit/Browse%20examples/CustomAnnotation.swift>
[SkinsSource]: <https://github.com/Sygic/sygic-maps-kit-ios/blob/develop/Example/SygicMapsKit/Browse%20examples/Skins.swift>
[MarkersSource]: <https://github.com/Sygic/sygic-maps-kit-ios/blob/develop/Example/SygicMapsKit/Browse%20examples/Markers.swift>
[SelectionsSource]: <https://github.com/Sygic/sygic-maps-kit-ios/blob/develop/Example/SygicMapsKit/Browse%20examples/SelectionModes.swift>