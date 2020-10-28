# PreviewItemStyle

Single item style

``` swift
@available(iOS 13, *) public protocol PreviewItemStyle
```

## Requirements

### body(content:​configuration:​)

Creates a view that represents single item of a preview.

``` swift
func body(content: AnyView, configuration: Self.Configuration) -> AnyView
```

#### Parameters

  - content: preview content
  - configuration: the properties of the preview.
