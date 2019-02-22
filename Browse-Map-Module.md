Before you start, please use [README][MapsKitREADME] to learn how to integrate this module into your project.

## Browse Map - Default

The most basic example. It shows the Browse Map module with zero lines of configuration.

<p align="center"><img src="https://github.com/Sygic/sygic-maps-kit-ios/raw/develop/Assets/wiki/BrowseMap_default.png" alt="Browse Map - Default"></p>

### Code
```
// magic
let browseMap = justWorkPlease()
```

### Sample
* [SOURCE CODE][]

## Browse Map - Full Configuration

It shows the Browse Map module with all available configuration attributes.

<p align="center"><img src="https://github.com/Sygic/sygic-maps-kit-ios/raw/develop/Assets/wiki/BrowseMap_full.png" alt="Browse Map - Default"></p>

### Code
```
// magic
let browseMap = justWorkPlease()
```

### Sample
* [SOURCE CODE][]

## Browse Map - Tap Handling

This sample allows you to handle taps to map on your own. Object needs to implement `SYMKBrowseMapViewControllerDelegate` protocol, so be delegate of `SYMKBrowseMapViewController`.

<p align="center"><img src="https://github.com/Sygic/sygic-maps-kit-ios/raw/develop/Assets/wiki/BrowseMap_full.png" alt="Browse Map - Default"></p>

### Code
```
let browseMap = SYMKBrowseMapViewController()
browseMap.delegate = self

func browseMapController(_ browseController: SYMKBrowseMapViewController, didSelect data: SYMKPoiDataProtocol) {
    // Data
}
```

### Sample
* [SOURCE CODE][]



[MapsKitREADME]: <https://github.com/Sygic/sygic-maps-kit-ios/tree/develop>
[BrowseMapFull]: <https://github.com/Sygic/sygic-maps-kit-ios/raw/develop/Assets/wiki/BrowseMap_full.png>
[BrowseMapTapHandling]: <https://github.com/Sygic/sygic-maps-kit-ios/raw/develop/Assets/wiki/BrowseMap_tapHandling.png>
[BrowseMapAnnotations]: <https://github.com/Sygic/sygic-maps-kit-ios/raw/develop/Assets/wiki/BrowseMap_annotation.png>
[BrowseMapSkins]: <https://github.com/Sygic/sygic-maps-kit-ios/raw/develop/Assets/wiki/BrowseMap_skins.png>
[BrowseMapMarkers]: <https://github.com/Sygic/sygic-maps-kit-ios/raw/develop/Assets/wiki/BrowseMap_markers.png>
[BrowseMapSelectionModes]: <https://github.com/Sygic/sygic-maps-kit-ios/raw/develop/Assets/wiki/BrowseMap_selections.png>