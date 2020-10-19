# UICatalogPresentable

``` swift
public protocol UICatalogPresentable
```

## Requirements

### apply(previewModel:​)

``` swift
func apply(previewModel: PreviewModel)
```

### previewModels

``` swift
var previewModels: [PreviewModel]
```

### makePreviewInstance()

``` swift
static func makePreviewInstance() -> Self
```

### preview(with:​)

``` swift
@available(iOS 13, *) func preview(with model: PreviewModel) -> AnyView
```
