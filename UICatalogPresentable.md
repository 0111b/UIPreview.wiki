# UICatalogPresentable

Item that can be presented in the UICatalog

``` swift
public protocol UICatalogPresentable
```

## Requirements

### apply(previewModel:​)

Applies data to the instance

``` swift
func apply(previewModel: PreviewModel)
```

#### Parameters

  - previewModel: data used in the preview

### previewModels

List of different data configurations used in the preview

``` swift
var previewModels: [PreviewModel]
```

### makePreviewInstance()

Generates new instance for the preview

``` swift
static func makePreviewInstance() -> Self
```

### preview(with:​)

Applies preview data

``` swift
@available(iOS 13, *) func preview(with model: PreviewModel) -> AnyView
```

#### Parameters

  - model: preview data
