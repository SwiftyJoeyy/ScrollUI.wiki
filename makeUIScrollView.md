# makeUIScrollView

When creating a `ScrollViewStyle`, you can optionally implement the following function:

```
func makeUIScrollView(_ scrollView: UIScrollView) {
}
```

This implementation allows you to further customize the `ScrollView`, giving you even more control over what the user experiences.

Please Note: **Do not** assign the `UIScrollViewDelegate` as it'll be overridden. You can subclass `ScrollViewContainer` to implement custom functions & extend the delegate, then use it with `makeCoordinator`.