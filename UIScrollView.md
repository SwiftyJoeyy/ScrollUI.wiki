[Back](https://github.com/TimmysApp/ScrollViewStyle/wiki)
# makeUIScrollView

When creating a `ScrollViewStyle`, you can optionally implement the following function:

```
func make(uiScrollView: UIScrollView) {
}
```

This implementation allows you to further customize the `ScrollView`, giving you even more control over what the user experiences by introspecting `UIScrollView`.

* Warning: **Do not** assign the `UIScrollViewDelegate` as it'll be overridden. You can subclass `ScrollViewContainer` to implement custom logic & extend the delegate, then use it with `makeCoordinator`.

* Examples:

```
func make(uiScrollView: UIScrollView) {
    uiScrollView.bounces = false
}
```

```
func make(uiScrollView: UIScrollView) {
    uiScrollView.indicatorStyle = .black
}
```

* Info: Checkout [`UIScrollView`](https://developer.apple.com/documentation/uikit/uiscrollview) for more info.