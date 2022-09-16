In order to use a custom Coordinator for you ScrollView style, you must implement the following function:

```
func makeCoordinator() -> some Delegate {
}
```

It is recommended that you create a class & subclass it from `ScrollViewCoordinator`. Otherwise, your class must inherit from the `Delegate` protocol:

``` 
protocol Delegate: AnyObject, ObservableObject, UIScrollViewDelegate {
    var offset: CGFloat {get set}
    func scrollViewDidScroll(_ scrollView: UIScrollView)
}
```