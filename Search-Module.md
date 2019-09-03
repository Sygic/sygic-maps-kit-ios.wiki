## Search - Default

The most basic example. It shows the Search module with zero lines of configuration.

<p align="center"><img src="https://raw.githubusercontent.com/wiki/Sygic/sygic-maps-kit-ios/assets/Search_default.gif" alt="Search - Default"></p>

### Code
```swift
let search = SYMKSearchViewController()
```

## Browse Map with Search

In this sample, browse module has a custom action button with a search icon. The search module is presented after a tap on the search button.

<p align="center"><img src="https://raw.githubusercontent.com/wiki/Sygic/sygic-maps-kit-ios/assets/Search_browsemap.gif" alt="Search - with Browse Map"></p>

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

This sample shows search results on the map as pins.

<p align="center"><img src="https://raw.githubusercontent.com/wiki/Sygic/sygic-maps-kit-ios/assets/Search_resultsonmap.gif" alt="Search - results on map"></p>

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

func searchController(_ searchController: SYMKSearchViewController, willShowMessageFor searchState: SYRequestResultState) -> String? {
    // handle error search states
}
```

### Sample
* [SOURCE CODE][BrowseMapSearchResults]

## Prefill Search

This sample shows all possible inputs for the search module. You can set search coordinates, a maximum number of results and you can prefill search with some text.

<p align="center"><img src="https://raw.githubusercontent.com/wiki/Sygic/sygic-maps-kit-ios/assets/Search_prefill.gif" alt="Search - prefill"></p>

### Code
```swift
let searchModule = SYMKSearchViewController()
searchModule.searchCoordinates = SYGeoCoordinate(latitude: 48.147128, longitude: 17.103641)!
searchModule.maxResultsCount = 5
searchModule.prefillSearch(with: "Sygic")
```


[BrowseMapSearch]: <https://github.com/Sygic/sygic-maps-kit-ios/blob/develop/Example/SygicMapsKit/Search%20examples/BrowseMapWithSearch.swift>
[BrowseMapSearchResults]: <https://github.com/Sygic/sygic-maps-kit-ios/blob/develop/Example/SygicMapsKit/Search%20examples/BrowseMapWithSearchResults.swift>