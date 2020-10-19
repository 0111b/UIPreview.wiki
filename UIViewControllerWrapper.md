# UIViewControllerWrapper

``` swift
@available(iOS 13, *) public struct UIViewControllerWrapper<ContentView: UIViewController>: UIViewControllerRepresentable
```

## Inheritance

`UIViewControllerRepresentable`

## Initializers

### `init(_:update:)`

``` swift
public init(_ builder: @autoclosure @escaping () -> ContentView, update: @escaping (ContentView) -> Void = { _ in })
```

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
