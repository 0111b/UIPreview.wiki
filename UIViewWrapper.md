# UIViewWrapper

Generic helper to display `UIView` in the Swift UI

``` swift
@available(iOS 13, *) public struct UIViewWrapper<ContentView: UIView>: UIViewRepresentable
```

## Inheritance

`UIViewRepresentable`

## Initializers

### `init(_:update:)`

Make new instance with given parameters

``` swift
public init(_ builder: @autoclosure @escaping () -> ContentView, update: @escaping (ContentView) -> Void = { _ in })
```

#### Parameters

  - builder: describes how to build content
  - update: describes how to update content

## Methods

### `makeUIView(context:)`

``` swift
public func makeUIView(context: Context) -> ContentView
```

### `updateUIView(_:context:)`

``` swift
public func updateUIView(_ uiView: ContentView, context: Context)
```

### `makeCoordinator()`

``` swift
public func makeCoordinator() -> ViewCoordinator<ContentView>
```
