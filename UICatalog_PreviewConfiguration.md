# UICatalog.PreviewConfiguration

Configuration which will be used for preview generation

``` swift
@available(iOS 13, *) public struct PreviewConfiguration
```

## Initializers

### `init(themes:contentSize:size:)`

Creates new instance

``` swift
public init(themes: [UICatalog.Theme] = UICatalog.Theme.allCases, contentSize: [UIContentSizeCategory] = [.unspecified], size: CGSize? = nil)
```

#### Parameters

  - themes: list of themes
  - contentSize: list of content sizes
  - size: required size

## Methods

### `with(size:)`

Adjusts the size of the generated preview

``` swift
public func with(size newSize: CGSize) -> UICatalog.PreviewConfiguration
```

#### Parameters

  - newSize: required size

#### Returns

updated configuration

### `with(itemStyle:)`

Sets the style of a single preview item

``` swift
public func with(itemStyle: PreviewItemStyle) -> UICatalog.PreviewConfiguration
```

#### Parameters

  - itemStyle: item style

#### Returns

updated configuration
