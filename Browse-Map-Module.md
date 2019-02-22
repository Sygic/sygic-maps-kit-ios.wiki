Before you start, please use [README][MapsKitREADME] to learn how to integrate this module into your project.

## Browse Map - Default

The most basic example. It shows the Browse Map module with zero lines of configuration.

<p align="center"><img src="https://github.com/Sygic/sygic-maps-kit-ios/raw/develop/Assets/wiki/BrowseMap_default.png" alt="Browse Map - Default"></p>

### Code
```swift
let browseMap = SYMKBrowseMapViewController()
```

## Browse Map - Full Configuration

It shows the Browse Map module with all available configuration attributes.

<p align="center"><img src="https://github.com/Sygic/sygic-maps-kit-ios/raw/develop/Assets/wiki/BrowseMap_full.png" alt="Browse Map - Full Configuration"></p>

### Code
```swift
let browseMap = SYMKBrowseMapViewController()
browseMap.showUserLocation = true
browseMap.useCompass = true
browseMap.useZoomControl = true
browseMap.useRecenterButton = true
browseMap.mapSelectionMode = .all
browseMap.bounceDefaultPoiDetailFirstTime = true
browseMap.mapState.geoCenter = SYGeoCoordinate(latitude: 48.147128, longitude: 17.103641)!
browseMap.mapState.zoom = 16
```

## Browse Map - Tap Handling

This sample allows you to handle taps to map on your own. Object needs to implement `SYMKBrowseMapViewControllerDelegate` protocol, so be delegate of `SYMKBrowseMapViewController`.

<p align="center"><img src="https://github.com/Sygic/sygic-maps-kit-ios/raw/develop/Assets/wiki/BrowseMap_tapHandling.png" alt="Browse Map - Tap Handling"></p>

### Code
```swift
let browseMap = SYMKBrowseMapViewController()
browseMap.delegate = self
```
`SYMKBrowseMapViewControllerDelegate` protocol implementation:
```swift
func browseMapController(_ browseController: SYMKBrowseMapViewController, didSelect data: SYMKPoiDataProtocol) {
    // Data
}
```

### Sample
* [SOURCE CODE][TapHandlingSource]

## Browse Map - Annotations

This sample allows you to add custom views, annotations to the map.

<p align="center"><img src="https://github.com/Sygic/sygic-maps-kit-ios/raw/develop/Assets/wiki/BrowseMap_annotation.png" alt="Browse Map - Annotations"></p>

### Code
```swift
let browseMap = SYMKBrowseMapViewController()
browseMap.annotationDelegate = self

let annotation = SYAnnotation()
annotation.coordinate = SYGeoCoordinate(latitude: 48.147128, longitude: 17.103641)!
browseMap.addAnnotation(annotation)
```
`SYMKBrowserMapViewControllerAnnotationDelegate` protocol implementation:
```swift
func browseMapController(_ browseController: SYMKBrowseMapViewController, wantsViewFor annotation: SYAnnotation) -> SYAnnotationView {
   let annotationView: CustomAnnotationView
   if let dequeueView = browseController.dequeueReusableAnnotation(for: "reuseIdentifier") {
       annotationView = dequeueView
   } else {
       annotationView = CustomAnnotationView() 
   }
   annotationView.anchorPoint = CGPoint(x: 0.5, y: 1)
   return annotationView
}
```

### Sample
* [SOURCE CODE][AnnotationSource]

## Browse Map - Skins

This sample allows you to add custom views, annotations to map.

<p align="center"><img src="https://github.com/Sygic/sygic-maps-kit-ios/raw/develop/Assets/wiki/BrowseMap_skins.png" alt="Browse Map - Skins"></p>

### Code
```
// magic
let browseMap = justWorkPlease()
```

### Sample
* [SOURCE CODE][]

## Browse Map - Markers

This sample allows you to add custom views, annotations to map.

<p align="center"><img src="https://github.com/Sygic/sygic-maps-kit-ios/raw/develop/Assets/wiki/BrowseMap_markers.png" alt="Browse Map - Markers"></p>

### Code
```
// magic
let browseMap = justWorkPlease()
```

### Sample
* [SOURCE CODE][]

## Browse Map - Selection Modes

This sample allows you to add custom views, annotations to map.

<p align="center"><img src="https://github.com/Sygic/sygic-maps-kit-ios/raw/develop/Assets/wiki/BrowseMap_selections.png" alt="Browse Map - Selection Modes"></p>

### Code
```
// magic
let browseMap = justWorkPlease()
```

### Sample
* [SOURCE CODE][]



[MapsKitREADME]: <https://github.com/Sygic/sygic-maps-kit-ios/tree/develop>
[TapHandlingSource]: <https://github.com/Sygic/sygic-maps-kit-ios/blob/develop/Example/SygicMapsKit/Browse%20examples/TapHandling.swift>
[AnnotationSource]: <https://github.com/Sygic/sygic-maps-kit-ios/blob/develop/Example/SygicMapsKit/Browse%20examples/CustomAnnotation.swift>