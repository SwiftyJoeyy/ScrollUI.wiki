[Home](https://github.com/TimmysApp/ScrollViewStyle/wiki)

# Body

One of the requirements of the protocol is the following function:

```
func make(body: AnyView, context: Context) -> some View {
}
```

This is the place where you should configure your `View`. `body` is the `ScrollView` to be modified. The function above returns some `View`, so you can do anything with the body that would normally do.

In addition to the above, you get access to `Context`:

```
struct Context: Equatable {
    var offset: CGFloat
    var direction: ScrollDirection?
    var proxy: GeometryProxy?
    var anchors = [ReaderAnchor]()
}
```

The values provided by `Context` are always up to date:

1. The `offset` property represents the realtime content offset of the `ScrollView`;
2. When the scrollView is in the proccess of scrolling, `direction` will hold either up or down. When the ScrollView is stationery, `direction` will be nil.
3. `proxy` is the result of the `GeometryReader` wrapping the `ScrollView`. You can access the `ScrollView`’s `CoordinateSpace` using `.scrollView`.
4. anchors is an array of `View` ids that you can use to identify their `GeometryProxy`.

***

* **Warning**: In a future release the `body` will change from being an `AnyView` to a generic `Content`.

