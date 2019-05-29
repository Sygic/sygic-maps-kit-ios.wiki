## Search - Default

The most basic example. It shows the Search module with zero lines of configuration.

// .gif

### Code
```swift
let search = SYMKSearchViewController()
```

## Browse Map with Search

// .gif

### Code
```swift
let browseMap = SYMKBrowseMapViewController()
browseMap.setupActionButton(with: nil, icon: SYUIIcon.search) { [unowned self] in
    let searchModule = SYMKSearchViewController()
    presentModule(searchModule)
}
presentModule(browseMap)
```

### Sample
* [SOURCE CODE][BrowseMapSearch]

## Search Results on Map

// .gif

### Code
```swift
let browseMap = SYMKBrowseMapViewController()
browseMap.setupActionButton(with: nil, icon: SYUIIcon.search) { [unowned self] in
    let searchModule = SYMKSearchViewController()
    searchModule.delegate = self
    presentModule(searchModule)
}
presentModule(browseMap)
```
`SYMKSearchViewControllerDelegate` protocol implementation:
```swift
func searchController(_ searchController: SYMKSearchViewController, didSearched results: [SYSearchResult]) {
    // handle search results
}
```

### Sample
* [SOURCE CODE][BrowseMapSearchResults]

## Prefill Search

// .gif

### Code
```swift
let searchModule = SYMKSearchViewController()
searchModule.searchCoordinates = SYGeoCoordinate(latitude: 48.147128, longitude: 17.103641)!
searchModule.prefillSearch(with: "Sygic")
```


[BrowseMapSearch]: <https://github.com/Sygic/sygic-maps-kit-ios/blob/develop/Example/SygicMapsKit/Search%20examples/BrowseMapWithSearch.swift>
[BrowseMapSearchResults]: <https://github.com/Sygic/sygic-maps-kit-ios/blob/develop/Example/SygicMapsKit/Search%20examples/BrowseMapWithSearchResults.swift>
