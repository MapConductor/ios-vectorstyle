# MapConductor Vector Style

`ios-vectorstyle` adjusts a MapLibre vector style with declarative rules -- colours, visibility,
whole layer roles such as roads or labels -- and applies the result the same way on every map.
It is the iOS counterpart of android-sdk's `android-vectorstyle`.

```swift
import MapConductorVectorStyle

let style = VectorStyle(
    document: .currentDesign,
    rules: StyleRules.build { rules in
        rules.all { $0.color = .black }
        rules.role(LayerRole.label) { $0.visible = false }
        rules.role(LayerRole.road) { $0.color = .white }
    }
)
```

- **Maps that read vector styles** (MapLibre, Mapbox, MapTiler) are given the adjusted document and,
  when the rules change, only the per-layer differences: nothing is reloaded.
- **Maps that cannot** (Google Maps, HERE, ArcGIS, ...) are handed raster tiles drawn from the
  adjusted document, when a rasteriser from `ios-vectortile` is passed.

`onDiagnostics` reports how many layers each rule matched, which rules matched none, and what the
backend or the rasteriser would not take, so a rule written for the wrong tile schema does not fail
silently.

The style compiler is native code built by
[MapConductor/vectortile](https://github.com/MapConductor/vectortile) (`scripts/build-ios-style.sh`)
and copied into `MvtStyle.xcframework` by its `scripts/sync-sdk.sh`. This module depends on
`ios-sdk-core` only; it draws nothing itself.

## Installation

When developing inside the MapConductor SDK repository, add the local package:

```swift
dependencies: [
    .package(path: "../ios-vectorstyle"),
]
```

For published artifacts:

```swift
dependencies: [
    .package(url: "https://github.com/MapConductor/ios-vectorstyle", from: "1.5.0"),
]
```

## License

Apache-2.0
