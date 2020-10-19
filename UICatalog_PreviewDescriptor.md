# UICatalog.PreviewDescriptor

``` swift
@available(iOS 14, *) public struct PreviewDescriptor: Identifiable, Hashable
```

## Inheritance

`Hashable`, `Identifiable`

## Initializers

### `init(_:configuration:title:)`

``` swift
init<Content>(_ content: Content.Type, configuration: UICatalog.PreviewConfiguration = .init(), title: String? = nil) where Content: UIViewCatalogPresentable
```

### `init(_:title:)`

``` swift
init(_ content: UICatalog.PreviewDescriptor, title: String? = nil)
```

### `init(_:title:)`

``` swift
init(_ content: [UICatalog.PreviewDescriptor], title: String? = nil)
```

## Properties

### `id`

``` swift
let id: String
```

### `title`

``` swift
let title: String
```

### `preview`

``` swift
var preview: Preview
```

## Methods

### `hash(into:)`

``` swift
public func hash(into hasher: inout Hasher)
```

### `==(lhs:rhs:)`

``` swift
public static func ==(lhs: PreviewDescriptor, rhs: PreviewDescriptor) -> Bool
```
