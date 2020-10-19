# UIViewControllerWrapper

Generic helper to display `UIViewController` in the Swift UI

``` swift
@available(iOS 13, *) public struct UIViewControllerWrapper<ContentView: UIViewController>: UIViewControllerRepresentable
```

## Inheritance

`UIViewControllerRepresentable`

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

### `makeUIViewController(context:)`

``` swift
public func makeUIViewController(context: Context) -> ContentView
```

### `updateUIViewController(_:context:)`

``` swift
public func updateUIViewController(_ uiViewController: ContentView, context: Context)
```

### `makeCoordinator()`

``` swift
public func makeCoordinator() -> ViewCoordinator<ContentView>
```
