# UICatalog.PreviewDescriptor

Describes the preview that will be generated

``` swift
@available(iOS 14, *) public struct PreviewDescriptor: Identifiable, Hashable
```

## Inheritance

`Hashable`, `Identifiable`

## Initializers

### `init(_:configuration:title:)`

Creates the instance from suitable `UIView` subtype

``` swift
init<Content>(_ content: Content.Type, configuration: UICatalog.PreviewConfiguration = .init(), title: String? = nil) where Content: UIViewCatalogPresentable
```

#### Parameters

  - content: reference to the type that can be converted to the preview
  - configuration: preview configuration
  - title: preview title

### `init(_:title:)`

Group multiple previews together

``` swift
init(_ content: UICatalog.PreviewDescriptor, title: String? = nil)
```

#### Parameters

  - content: list of the previews
  - title: preview title

### `init(_:title:)`

Group multiple previews together

``` swift
init(_ content: [UICatalog.PreviewDescriptor], title: String? = nil)
```

#### Parameters

  - content: list of the previews
  - title: preview title

## Properties

### `id`

Unique identifier

``` swift
let id: String
```

### `title`

Preview title

``` swift
let title: String
```

## Methods

### `preview()`

Returns generated preview

``` swift
public func preview() -> Preview
```

### `hash(into:)`

``` swift
public func hash(into hasher: inout Hasher)
```

### `==(lhs:rhs:)`

``` swift
public static func ==(lhs: PreviewDescriptor, rhs: PreviewDescriptor) -> Bool
```
