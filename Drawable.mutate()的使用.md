/**
 * Make this drawable mutable. This operation cannot be reversed. A mutable
 * drawable is guaranteed to not share its state with any other drawable.
 * This is especially useful when you need to modify properties of drawables
 * loaded from resources. By default, all drawables instances loaded from
 * the same resource share a common state; if you modify the state of one
 * instance, all the other instances will receive the same modification.
 *
 * Calling this method on a mutable Drawable will have no effect.
 *
 * @return This drawable.
 * @see ConstantState
 * @see #getConstantState()
 */
public Drawable mutate() {
    return this;
}

翻译过来就是：
使这个drawable变得状态不定。这个操作不能还原（变为不定后就不能变为原来的状态）。一个状态不定的drawable可以保证它不与其他任何一个drawabe共享它的状态。这对于你需要更改从同一资源加载来的drawable的属性时非常有用。默认情况下，所有的从同一资源（R.drawable.XXX）加载来的drawable实例都共享一个共用的状态，如果你更改一个实例的状态，其他所有的实例都会收到相同的通知。这个方法对于已经是mutable的drawable没有效果。


android中从同一个资源文件中加载出来的drawable会共享状态，如果你加载出来多个drawable，当改变了其中一个的状态时，其他drawable的状态也会相应改变。

如果把这个drawable变为mutate drawable后，这个drawable就不会与其他drawable共享状态。

特别注意，这个mutate操作是不可逆转的。


简单讲讲，其实就是如果多个控件使用同一个Drawable，如果其中一个控件的Drawable发生改变，其他所有的Drawable都会发生改变。如果使用Drawable.mutate()，就可以从Drawable里新建一个不可变的实例，那么当这个Drawable发生改变时，不会导致其他的Drawable发生改变。