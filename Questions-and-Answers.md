### Do I have my `Activity` to extend `ReampAppCompatActivity`?

Reamp provides a couple of handy classes such as `ReampAppCompatActivity`, `ReampFragment` (from the support library) to use as a base class for your Activities and Fragments, but you don't have to extend them if you don't want to. In general, your activity, fragment, or custom view should implement `ReampView` interface and connect itself to a presenter through `MvpDelegate` class, just like `ReampAppCompatActivity`, `ReampFragment` do.

### Do I have to call `sendStateModel()` when I change `stateModel` content?

Yes, Reamp does not track changes to your `stateModel` object. You should call `stateModel` manually to notify the view that the state has been changed. Also, you can design your `StateModel` class to automatically call `sendStateModel()` when you change a StateModel field. Or invent your own way, it's up to you.

### When is `onStateChanged()` first called?

When you connect your view to a presenter through `MvpDelegate.connect()`. If you use `ReampAppCompatActivity` or `ReampFragment` it is called within `onStart()`

