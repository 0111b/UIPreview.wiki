# UICatalog.PreviewConfiguration

Configuration which will be used for preview generation

``` swift
public struct PreviewConfiguration
```

## Initializers

### `init(themes:contentSize:size:)`

Creates new instance

``` swift
public init(themes: [Theme] = Theme.allCases, contentSize: [UIContentSizeCategory] = [.unspecified], size: CGSize? = nil)
```

#### Parameters

  - themes: list of themes
  - contentSize: list of content sizes
  - size: required size

## Methods

### `with(size:)`

Adjusts the size of the generated preview

``` swift
public func with(size newSize: CGSize) -> PreviewConfiguration
```

#### Parameters

  - newSize: required size

#### Returns

updated configuration
