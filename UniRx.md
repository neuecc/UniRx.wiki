## `AnimationCurveReactiveProperty`

Inspectable ReactiveProperty.
```csharp
public class UniRx.AnimationCurveReactiveProperty
    : ReactiveProperty<AnimationCurve>, IReactiveProperty<AnimationCurve>, IReadOnlyReactiveProperty<AnimationCurve>, IObservable<AnimationCurve>, IDisposable, IOptimizedObservable<AnimationCurve>

```

## `AotSafeExtensions`

```csharp
public static class UniRx.AotSafeExtensions

```

Static Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `IEnumerable<T>` | AsSafeEnumerable(this `IEnumerable<T>` source) |  | 


## `AsyncMessageBroker`

In-Memory PubSub filtered by Type.
```csharp
public class UniRx.AsyncMessageBroker
    : IAsyncMessageBroker, IAsyncMessagePublisher, IAsyncMessageReceiver, IDisposable

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | Dispose() |  | 
| `IObservable<Unit>` | PublishAsync(`T` message) |  | 
| `IDisposable` | Subscribe(`Func<T, IObservable<Unit>>` asyncMessageReceiver) |  | 


Static Fields

| Type | Name | Summary | 
| --- | --- | --- | 
| `IAsyncMessageBroker` | Default | AsyncMessageBroker in Global scope. | 


## `AsyncOperationExtensions`

```csharp
public static class UniRx.AsyncOperationExtensions

```

Static Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `IObservable<T>` | AsAsyncOperationObservable(this `T` asyncOperation, `IProgress<Single>` progress = null) |  | 
| `IObservable<AsyncOperation>` | AsObservable(this `AsyncOperation` asyncOperation, `IProgress<Single>` progress = null) | If you needs return value, use AsAsyncOperationObservable instead. | 


## `AsyncReactiveCommand`

Variation of ReactiveCommand, when executing command then CanExecute = false after CanExecute = true.
```csharp
public class UniRx.AsyncReactiveCommand
    : AsyncReactiveCommand<Unit>, IAsyncReactiveCommand<Unit>

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `IDisposable` | Execute() |  | 


## `AsyncReactiveCommand<T>`

Variation of ReactiveCommand, canExecute is changed when executing command then CanExecute = false after CanExecute = true.
```csharp
public class UniRx.AsyncReactiveCommand<T>
    : IAsyncReactiveCommand<T>

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `IReadOnlyReactiveProperty<Boolean>` | CanExecute |  | 
| `Boolean` | IsDisposed |  | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `IDisposable` | Execute(`T` parameter) | Push parameter to subscribers when CanExecute. | 
| `IDisposable` | Subscribe(`Func<T, IObservable<Unit>>` asyncAction) | Subscribe execute. | 


## `AsyncReactiveCommandExtensions`

```csharp
public static class UniRx.AsyncReactiveCommandExtensions

```

Static Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `IDisposable` | BindTo(this `AsyncReactiveCommand<Unit>` command, `Button` button) | Bind AsyncRaectiveCommand to button's interactable and onClick. | 
| `IDisposable` | BindToOnClick(this `AsyncReactiveCommand<Unit>` command, `Button` button, `Func<Unit, IObservable<Unit>>` asyncOnClick) | Bind AsyncRaectiveCommand to button's interactable and onClick and register async action to command. | 
| `IDisposable` | BindToOnClick(this `Button` button, `Func<Unit, IObservable<Unit>>` asyncOnClick) | Bind AsyncRaectiveCommand to button's interactable and onClick and register async action to command. | 
| `IDisposable` | BindToOnClick(this `Button` button, `IReactiveProperty<Boolean>` sharedCanExecuteSource, `Func<Unit, IObservable<Unit>>` asyncOnClick) | Bind AsyncRaectiveCommand to button's interactable and onClick and register async action to command. | 
| `AsyncReactiveCommand` | ToAsyncReactiveCommand(this `IReactiveProperty<Boolean>` sharedCanExecuteSource) |  | 
| `AsyncReactiveCommand<T>` | ToAsyncReactiveCommand(this `IReactiveProperty<Boolean>` sharedCanExecuteSource) |  | 


## `AsyncSubject<T>`

```csharp
public class UniRx.AsyncSubject<T>
    : ISubject<T>, ISubject<T, T>, IObserver<T>, IObservable<T>, IOptimizedObservable<T>, IDisposable

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Boolean` | HasObservers |  | 
| `Boolean` | IsCompleted |  | 
| `T` | Value |  | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | Dispose() |  | 
| `Boolean` | IsRequiredSubscribeOnCurrentThread() |  | 
| `void` | OnCompleted() |  | 
| `void` | OnError(`Exception` error) |  | 
| `void` | OnNext(`T` value) |  | 
| `IDisposable` | Subscribe(`IObserver<T>` observer) |  | 


## `BehaviorSubject<T>`

```csharp
public class UniRx.BehaviorSubject<T>
    : ISubject<T>, ISubject<T, T>, IObserver<T>, IObservable<T>, IDisposable, IOptimizedObservable<T>

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Boolean` | HasObservers |  | 
| `T` | Value |  | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | Dispose() |  | 
| `Boolean` | IsRequiredSubscribeOnCurrentThread() |  | 
| `void` | OnCompleted() |  | 
| `void` | OnError(`Exception` error) |  | 
| `void` | OnNext(`T` value) |  | 
| `IDisposable` | Subscribe(`IObserver<T>` observer) |  | 


## `BooleanDisposable`

```csharp
public class UniRx.BooleanDisposable
    : IDisposable, ICancelable

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Boolean` | IsDisposed |  | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | Dispose() |  | 


## `BooleanNotifier`

Notify boolean flag.
```csharp
public class UniRx.BooleanNotifier
    : IObservable<Boolean>

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Boolean` | Value | Current flag value | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `IDisposable` | Subscribe(`IObserver<Boolean>` observer) | Subscribe observer. | 
| `void` | SwitchValue() | Set and raise reverse value. | 
| `void` | TurnOff() | Set and raise false if current value isn't false. | 
| `void` | TurnOn() | Set and raise true if current value isn't true. | 


## `BoolReactiveProperty`

Inspectable ReactiveProperty.
```csharp
public class UniRx.BoolReactiveProperty
    : ReactiveProperty<Boolean>, IReactiveProperty<Boolean>, IReadOnlyReactiveProperty<Boolean>, IObservable<Boolean>, IDisposable, IOptimizedObservable<Boolean>

```

## `BoundsReactiveProperty`

Inspectable ReactiveProperty.
```csharp
public class UniRx.BoundsReactiveProperty
    : ReactiveProperty<Bounds>, IReactiveProperty<Bounds>, IReadOnlyReactiveProperty<Bounds>, IObservable<Bounds>, IDisposable, IOptimizedObservable<Bounds>

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `IEqualityComparer<Bounds>` | EqualityComparer |  | 


## `ByteReactiveProperty`

Inspectable ReactiveProperty.
```csharp
public class UniRx.ByteReactiveProperty
    : ReactiveProperty<Byte>, IReactiveProperty<Byte>, IReadOnlyReactiveProperty<Byte>, IObservable<Byte>, IDisposable, IOptimizedObservable<Byte>

```

## `CancellationToken`

```csharp
public struct UniRx.CancellationToken

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Boolean` | IsCancellationRequested |  | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | ThrowIfCancellationRequested() |  | 


Static Fields

| Type | Name | Summary | 
| --- | --- | --- | 
| `CancellationToken` | Empty |  | 


## `CollectionAddEvent<T>`

```csharp
public struct UniRx.CollectionAddEvent<T>
    : IEquatable<CollectionAddEvent<T>>

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Int32` | Index |  | 
| `T` | Value |  | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Boolean` | Equals(`CollectionAddEvent<T>` other) |  | 
| `Int32` | GetHashCode() |  | 
| `String` | ToString() |  | 


## `CollectionMoveEvent<T>`

```csharp
public struct UniRx.CollectionMoveEvent<T>
    : IEquatable<CollectionMoveEvent<T>>

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Int32` | NewIndex |  | 
| `Int32` | OldIndex |  | 
| `T` | Value |  | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Boolean` | Equals(`CollectionMoveEvent<T>` other) |  | 
| `Int32` | GetHashCode() |  | 
| `String` | ToString() |  | 


## `CollectionRemoveEvent<T>`

```csharp
public struct UniRx.CollectionRemoveEvent<T>
    : IEquatable<CollectionRemoveEvent<T>>

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Int32` | Index |  | 
| `T` | Value |  | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Boolean` | Equals(`CollectionRemoveEvent<T>` other) |  | 
| `Int32` | GetHashCode() |  | 
| `String` | ToString() |  | 


## `CollectionReplaceEvent<T>`

```csharp
public struct UniRx.CollectionReplaceEvent<T>
    : IEquatable<CollectionReplaceEvent<T>>

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Int32` | Index |  | 
| `T` | NewValue |  | 
| `T` | OldValue |  | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Boolean` | Equals(`CollectionReplaceEvent<T>` other) |  | 
| `Int32` | GetHashCode() |  | 
| `String` | ToString() |  | 


## `ColorReactiveProperty`

Inspectable ReactiveProperty.
```csharp
public class UniRx.ColorReactiveProperty
    : ReactiveProperty<Color>, IReactiveProperty<Color>, IReadOnlyReactiveProperty<Color>, IObservable<Color>, IDisposable, IOptimizedObservable<Color>

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `IEqualityComparer<Color>` | EqualityComparer |  | 


## `CompositeDisposable`

```csharp
public class UniRx.CompositeDisposable
    : ICollection<IDisposable>, IEnumerable<IDisposable>, IEnumerable, IDisposable, ICancelable

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Int32` | Count | Gets the number of disposables contained in the CompositeDisposable. | 
| `Boolean` | IsDisposed | Gets a value that indicates whether the object is disposed. | 
| `Boolean` | IsReadOnly | Always returns false. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | Add(`IDisposable` item) | Adds a disposable to the CompositeDisposable or disposes the disposable if the CompositeDisposable is disposed. | 
| `void` | Clear() | Removes and disposes all disposables from the CompositeDisposable, but does not dispose the CompositeDisposable. | 
| `Boolean` | Contains(`IDisposable` item) | Determines whether the CompositeDisposable contains a specific disposable. | 
| `void` | CopyTo(`IDisposable[]` array, `Int32` arrayIndex) | Copies the disposables contained in the CompositeDisposable to an array, starting at a particular array index. | 
| `void` | Dispose() | Disposes all disposables in the group and removes them from the group. | 
| `IEnumerator<IDisposable>` | GetEnumerator() | Returns an enumerator that iterates through the CompositeDisposable. | 
| `Boolean` | Remove(`IDisposable` item) | Removes and disposes the first occurrence of a disposable from the CompositeDisposable. | 


## `CountChangedStatus`

Event kind of CountNotifier.
```csharp
public enum UniRx.CountChangedStatus
    : Enum, IComparable, IFormattable, IConvertible

```

Enum

| Value | Name | Summary | 
| --- | --- | --- | 
| `0` | Increment | Count incremented. | 
| `1` | Decrement | Count decremented. | 
| `2` | Empty | Count is zero. | 
| `3` | Max | Count arrived max. | 


## `CountNotifier`

Notify event of count flag.
```csharp
public class UniRx.CountNotifier
    : IObservable<CountChangedStatus>

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Int32` | Count |  | 
| `Int32` | Max |  | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | Decrement(`Int32` decrementCount = 1) | Decrement count and notify status. | 
| `IDisposable` | Increment(`Int32` incrementCount = 1) | Increment count and notify status. | 
| `IDisposable` | Subscribe(`IObserver<CountChangedStatus>` observer) | Subscribe observer. | 


## `DictionaryAddEvent<TKey, TValue>`

```csharp
public struct UniRx.DictionaryAddEvent<TKey, TValue>
    : IEquatable<DictionaryAddEvent<TKey, TValue>>

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `TKey` | Key |  | 
| `TValue` | Value |  | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Boolean` | Equals(`DictionaryAddEvent<TKey, TValue>` other) |  | 
| `Int32` | GetHashCode() |  | 
| `String` | ToString() |  | 


## `DictionaryDisposable<TKey, TValue>`

```csharp
public class UniRx.DictionaryDisposable<TKey, TValue>
    : IDisposable, IDictionary<TKey, TValue>, ICollection<KeyValuePair<TKey, TValue>>, IEnumerable<KeyValuePair<TKey, TValue>>, IEnumerable

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Int32` | Count |  | 
| `TValue` | Item |  | 
| `KeyCollection<TKey, TValue>` | Keys |  | 
| `ValueCollection<TKey, TValue>` | Values |  | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | Add(`TKey` key, `TValue` value) |  | 
| `void` | Clear() |  | 
| `Boolean` | ContainsKey(`TKey` key) |  | 
| `void` | Dispose() |  | 
| `Enumerator<TKey, TValue>` | GetEnumerator() |  | 
| `void` | GetObjectData(`SerializationInfo` info, `StreamingContext` context) |  | 
| `void` | OnDeserialization(`Object` sender) |  | 
| `Boolean` | Remove(`TKey` key) |  | 
| `Boolean` | TryGetValue(`TKey` key, `TValue&` value) |  | 


## `DictionaryRemoveEvent<TKey, TValue>`

```csharp
public struct UniRx.DictionaryRemoveEvent<TKey, TValue>
    : IEquatable<DictionaryRemoveEvent<TKey, TValue>>

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `TKey` | Key |  | 
| `TValue` | Value |  | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Boolean` | Equals(`DictionaryRemoveEvent<TKey, TValue>` other) |  | 
| `Int32` | GetHashCode() |  | 
| `String` | ToString() |  | 


## `DictionaryReplaceEvent<TKey, TValue>`

```csharp
public struct UniRx.DictionaryReplaceEvent<TKey, TValue>
    : IEquatable<DictionaryReplaceEvent<TKey, TValue>>

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `TKey` | Key |  | 
| `TValue` | NewValue |  | 
| `TValue` | OldValue |  | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Boolean` | Equals(`DictionaryReplaceEvent<TKey, TValue>` other) |  | 
| `Int32` | GetHashCode() |  | 
| `String` | ToString() |  | 


## `Disposable`

```csharp
public static class UniRx.Disposable

```

Static Fields

| Type | Name | Summary | 
| --- | --- | --- | 
| `IDisposable` | Empty |  | 


Static Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `IDisposable` | Create(`Action` disposeAction) |  | 
| `IDisposable` | CreateWithState(`TState` state, `Action<TState>` disposeAction) |  | 


## `DisposableExtensions`

```csharp
public static class UniRx.DisposableExtensions

```

Static Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `T` | AddTo(this `T` disposable, `ICollection<IDisposable>` container) |  | 
| `T` | AddTo(this `T` disposable, `GameObject` gameObject) |  | 
| `T` | AddTo(this `T` disposable, `Component` gameObjectComponent) |  | 
| `T` | AddTo(this `T` disposable, `ICollection<IDisposable>` container, `GameObject` gameObject) |  | 
| `T` | AddTo(this `T` disposable, `ICollection<IDisposable>` container, `Component` gameObjectComponent) |  | 


## `DoubleReactiveProperty`

Inspectable ReactiveProperty.
```csharp
public class UniRx.DoubleReactiveProperty
    : ReactiveProperty<Double>, IReactiveProperty<Double>, IReadOnlyReactiveProperty<Double>, IObservable<Double>, IDisposable, IOptimizedObservable<Double>

```

## `EventPattern<TEventArgs>`

Represents a .NET event invocation consisting of the weakly typed object that raised the event and the data that was generated by the event.
```csharp
public class UniRx.EventPattern<TEventArgs>
    : EventPattern<Object, TEventArgs>, IEquatable<EventPattern<Object, TEventArgs>>, IEventPattern<Object, TEventArgs>

```

## `EventPattern<TSender, TEventArgs>`

Represents a .NET event invocation consisting of the strongly typed object that raised the event and the data that was generated by the event.
```csharp
public class UniRx.EventPattern<TSender, TEventArgs>
    : IEquatable<EventPattern<TSender, TEventArgs>>, IEventPattern<TSender, TEventArgs>

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `TEventArgs` | EventArgs | Gets the event data that was generated by the event. | 
| `TSender` | Sender | Gets the sender object that raised the event. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Boolean` | Equals(`EventPattern<TSender, TEventArgs>` other) | Determines whether the current EventPattern<TSender, TEventArgs> object represents the same event as a specified EventPattern<TSender, TEventArgs> object. | 
| `Boolean` | Equals(`Object` obj) | Determines whether the current EventPattern<TSender, TEventArgs> object represents the same event as a specified EventPattern<TSender, TEventArgs> object. | 
| `Int32` | GetHashCode() | Returns the hash code for the current EventPattern<TSender, TEventArgs> instance. | 


## `FloatReactiveProperty`

Inspectable ReactiveProperty.
```csharp
public class UniRx.FloatReactiveProperty
    : ReactiveProperty<Single>, IReactiveProperty<Single>, IReadOnlyReactiveProperty<Single>, IObservable<Single>, IDisposable, IOptimizedObservable<Single>

```

## `FrameCountType`

```csharp
public enum UniRx.FrameCountType
    : Enum, IComparable, IFormattable, IConvertible

```

Enum

| Value | Name | Summary | 
| --- | --- | --- | 
| `0` | Update |  | 
| `1` | FixedUpdate |  | 
| `2` | EndOfFrame |  | 


## `FrameCountTypeExtensions`

```csharp
public static class UniRx.FrameCountTypeExtensions

```

Static Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `YieldInstruction` | GetYieldInstruction(this `FrameCountType` frameCountType) |  | 


## `FrameInterval<T>`

Represents a value associated with time interval information.  The time interval can represent the time it took to produce the value, the interval relative to a previous value, the value's delivery time relative to a base, etc.
```csharp
public struct UniRx.FrameInterval<T>
    : IEquatable<FrameInterval<T>>

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Int32` | Interval | Gets the interval. | 
| `T` | Value | Gets the value. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Boolean` | Equals(`FrameInterval<T>` other) | Determines whether the current FrameInterval<T> value has the same Value and Interval as a specified FrameInterval<T> value. | 
| `Boolean` | Equals(`Object` obj) | Determines whether the current FrameInterval<T> value has the same Value and Interval as a specified FrameInterval<T> value. | 
| `Int32` | GetHashCode() | Returns the hash code for the current FrameInterval<T> value. | 
| `String` | ToString() | Returns a string representation of the current FrameInterval<T> value. | 


## `IAsyncMessageBroker`

```csharp
public interface UniRx.IAsyncMessageBroker
    : IAsyncMessagePublisher, IAsyncMessageReceiver

```

## `IAsyncMessagePublisher`

```csharp
public interface UniRx.IAsyncMessagePublisher

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `IObservable<Unit>` | PublishAsync(`T` message) |  | 


## `IAsyncMessageReceiver`

```csharp
public interface UniRx.IAsyncMessageReceiver

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `IDisposable` | Subscribe(`Func<T, IObservable<Unit>>` asyncMessageReceiver) |  | 


## `IAsyncReactiveCommand<T>`

```csharp
public interface UniRx.IAsyncReactiveCommand<T>

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `IReadOnlyReactiveProperty<Boolean>` | CanExecute |  | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `IDisposable` | Execute(`T` parameter) |  | 
| `IDisposable` | Subscribe(`Func<T, IObservable<Unit>>` asyncAction) |  | 


## `ICancelable`

```csharp
public interface UniRx.ICancelable
    : IDisposable

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Boolean` | IsDisposed |  | 


## `IConnectableObservable<T>`

```csharp
public interface UniRx.IConnectableObservable<T>
    : IObservable<T>

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `IDisposable` | Connect() |  | 


## `IEventPattern<TSender, TEventArgs>`

Represents a .NET event invocation consisting of the strongly typed object that raised the event and the data that was generated by the event.
```csharp
public interface UniRx.IEventPattern<TSender, TEventArgs>

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `TEventArgs` | EventArgs | Gets the event data that was generated by the event. | 
| `TSender` | Sender | Gets the sender object that raised the event. | 


## `IGroupedObservable<TKey, TElement>`

```csharp
public interface UniRx.IGroupedObservable<TKey, TElement>
    : IObservable<TElement>

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `TKey` | Key |  | 


## `IMessageBroker`

```csharp
public interface UniRx.IMessageBroker
    : IMessagePublisher, IMessageReceiver

```

## `IMessagePublisher`

```csharp
public interface UniRx.IMessagePublisher

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | Publish(`T` message) |  | 


## `IMessageReceiver`

```csharp
public interface UniRx.IMessageReceiver

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `IObservable<T>` | Receive() |  | 


## `InspectorDisplayAttribute`

```csharp
public class UniRx.InspectorDisplayAttribute
    : PropertyAttribute, _Attribute

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | FieldName |  | 
| `Boolean` | NotifyPropertyChanged |  | 


## `InspectorDisplayDrawer`

```csharp
public class UniRx.InspectorDisplayDrawer
    : PropertyDrawer

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | EmitPropertyField(`Rect` position, `SerializedProperty` targetSerializedProperty, `GUIContent` label) |  | 
| `Single` | GetPropertyHeight(`SerializedProperty` property, `GUIContent` label) |  | 
| `void` | OnGUI(`Rect` position, `SerializedProperty` property, `GUIContent` label) |  | 


## `IntReactiveProperty`

Inspectable ReactiveProperty.
```csharp
public class UniRx.IntReactiveProperty
    : ReactiveProperty<Int32>, IReactiveProperty<Int32>, IReadOnlyReactiveProperty<Int32>, IObservable<Int32>, IDisposable, IOptimizedObservable<Int32>

```

## `IObservable<T>`

```csharp
public interface UniRx.IObservable<T>

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `IDisposable` | Subscribe(`IObserver<T>` observer) |  | 


## `IObserver<T>`

```csharp
public interface UniRx.IObserver<T>

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | OnCompleted() |  | 
| `void` | OnError(`Exception` error) |  | 
| `void` | OnNext(`T` value) |  | 


## `IObserver<TValue, TResult>`

Provides a mechanism for receiving push-based notifications and returning a response.
```csharp
public interface UniRx.IObserver<TValue, TResult>

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `TResult` | OnCompleted() | Notifies the observer of the end of the sequence. | 
| `TResult` | OnError(`Exception` exception) | Notifies the observer that an exception has occurred. | 
| `TResult` | OnNext(`TValue` value) | Notifies the observer of a new element in the sequence. | 


## `IOptimizedObservable<T>`

```csharp
public interface UniRx.IOptimizedObservable<T>
    : IObservable<T>

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Boolean` | IsRequiredSubscribeOnCurrentThread() |  | 


## `IPresenter`

[Obsolete]Infrastructure interface for PresenterBase`T
```csharp
public interface UniRx.IPresenter

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `GameObject` | gameObject |  | 
| `IPresenter` | Parent |  | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | Awake() |  | 
| `void` | ForceInitialize(`Object` argument) |  | 
| `void` | InitializeCore() |  | 
| `void` | RegisterParent(`IPresenter` parent) |  | 
| `void` | StartCapturePhase() |  | 


## `IProgress<T>`

```csharp
public interface UniRx.IProgress<T>

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | Report(`T` value) |  | 


## `IReactiveCollection<T>`

```csharp
public interface UniRx.IReactiveCollection<T>
    : IList<T>, ICollection<T>, IEnumerable<T>, IEnumerable, IReadOnlyReactiveCollection<T>

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Int32` | Count |  | 
| `T` | Item |  | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | Move(`Int32` oldIndex, `Int32` newIndex) |  | 


## `IReactiveCommand<T>`

```csharp
public interface UniRx.IReactiveCommand<T>
    : IObservable<T>

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `IReadOnlyReactiveProperty<Boolean>` | CanExecute |  | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Boolean` | Execute(`T` parameter) |  | 


## `IReactiveDictionary<TKey, TValue>`

```csharp
public interface UniRx.IReactiveDictionary<TKey, TValue>
    : IReadOnlyReactiveDictionary<TKey, TValue>, IEnumerable<KeyValuePair<TKey, TValue>>, IEnumerable, IDictionary<TKey, TValue>, ICollection<KeyValuePair<TKey, TValue>>

```

## `IReactiveProperty<T>`

```csharp
public interface UniRx.IReactiveProperty<T>
    : IReadOnlyReactiveProperty<T>, IObservable<T>

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `T` | Value |  | 


## `IReadOnlyReactiveCollection<T>`

```csharp
public interface UniRx.IReadOnlyReactiveCollection<T>
    : IEnumerable<T>, IEnumerable

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Int32` | Count |  | 
| `T` | Item |  | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `IObservable<CollectionAddEvent<T>>` | ObserveAdd() |  | 
| `IObservable<Int32>` | ObserveCountChanged(`Boolean` notifyCurrentCount = False) |  | 
| `IObservable<CollectionMoveEvent<T>>` | ObserveMove() |  | 
| `IObservable<CollectionRemoveEvent<T>>` | ObserveRemove() |  | 
| `IObservable<CollectionReplaceEvent<T>>` | ObserveReplace() |  | 
| `IObservable<Unit>` | ObserveReset() |  | 


## `IReadOnlyReactiveDictionary<TKey, TValue>`

```csharp
public interface UniRx.IReadOnlyReactiveDictionary<TKey, TValue>
    : IEnumerable<KeyValuePair<TKey, TValue>>, IEnumerable

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Int32` | Count |  | 
| `TValue` | Item |  | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Boolean` | ContainsKey(`TKey` key) |  | 
| `IObservable<DictionaryAddEvent<TKey, TValue>>` | ObserveAdd() |  | 
| `IObservable<Int32>` | ObserveCountChanged() |  | 
| `IObservable<DictionaryRemoveEvent<TKey, TValue>>` | ObserveRemove() |  | 
| `IObservable<DictionaryReplaceEvent<TKey, TValue>>` | ObserveReplace() |  | 
| `IObservable<Unit>` | ObserveReset() |  | 
| `Boolean` | TryGetValue(`TKey` key, `TValue&` value) |  | 


## `IReadOnlyReactiveProperty<T>`

```csharp
public interface UniRx.IReadOnlyReactiveProperty<T>
    : IObservable<T>

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Boolean` | HasValue |  | 
| `T` | Value |  | 


## `IScheduler`

```csharp
public interface UniRx.IScheduler

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `DateTimeOffset` | Now |  | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `IDisposable` | Schedule(`Action` action) |  | 
| `IDisposable` | Schedule(`TimeSpan` dueTime, `Action` action) |  | 


## `ISchedulerLongRunning`

```csharp
public interface UniRx.ISchedulerLongRunning

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `IDisposable` | ScheduleLongRunning(`Action<ICancelable>` action) |  | 


## `ISchedulerPeriodic`

```csharp
public interface UniRx.ISchedulerPeriodic

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `IDisposable` | SchedulePeriodic(`TimeSpan` period, `Action` action) |  | 


## `ISchedulerQueueing`

```csharp
public interface UniRx.ISchedulerQueueing

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | ScheduleQueueing(`ICancelable` cancel, `T` state, `Action<T>` action) |  | 


## `IStructuralComparable`

```csharp
public interface UniRx.IStructuralComparable

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Int32` | CompareTo(`Object` other, `IComparer` comparer) |  | 


## `IStructuralEquatable`

```csharp
public interface UniRx.IStructuralEquatable

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Boolean` | Equals(`Object` other, `IEqualityComparer` comparer) |  | 
| `Int32` | GetHashCode(`IEqualityComparer` comparer) |  | 


## `ISubject<T>`

```csharp
public interface UniRx.ISubject<T>
    : ISubject<T, T>, IObserver<T>, IObservable<T>

```

## `ISubject<TSource, TResult>`

```csharp
public interface UniRx.ISubject<TSource, TResult>
    : IObserver<TSource>, IObservable<TResult>

```

## `LazyTask`

```csharp
public abstract class UniRx.LazyTask

```

Fields

| Type | Name | Summary | 
| --- | --- | --- | 
| `BooleanDisposable` | cancellation |  | 


Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `TaskStatus` | Status |  | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | Cancel() |  | 
| `Coroutine` | Start() |  | 


Static Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `LazyTask<T>` | FromResult(`T` value) |  | 
| `Coroutine` | WhenAll(`LazyTask[]` tasks) |  | 
| `Coroutine` | WhenAll(`IEnumerable<LazyTask>` tasks) |  | 


## `LazyTask<T>`

```csharp
public class UniRx.LazyTask<T>
    : LazyTask

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Exception` | Exception | If faulted stock error. If completed or canceld, returns null. | 
| `T` | Result |  | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Coroutine` | Start() |  | 
| `String` | ToString() |  | 


Static Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `LazyTask<T>` | FromResult(`T` value) |  | 


## `LazyTaskExtensions`

```csharp
public static class UniRx.LazyTaskExtensions

```

Static Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `LazyTask<T>` | ToLazyTask(this `IObservable<T>` source) |  | 


## `LongReactiveProperty`

Inspectable ReactiveProperty.
```csharp
public class UniRx.LongReactiveProperty
    : ReactiveProperty<Int64>, IReactiveProperty<Int64>, IReadOnlyReactiveProperty<Int64>, IObservable<Int64>, IDisposable, IOptimizedObservable<Int64>

```

## `MainThreadDispatcher`

```csharp
public class UniRx.MainThreadDispatcher
    : MonoBehaviour

```

Static Fields

| Type | Name | Summary | 
| --- | --- | --- | 
| `CullingMode` | cullingMode |  | 


Static Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | InstanceName |  | 
| `Boolean` | IsInitialized |  | 


Static Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | CullAllExcessDispatchers() |  | 
| `void` | Initialize() |  | 
| `IObservable<Unit>` | LateUpdateAsObservable() |  | 
| `IObservable<Boolean>` | OnApplicationFocusAsObservable() |  | 
| `IObservable<Boolean>` | OnApplicationPauseAsObservable() |  | 
| `IObservable<Unit>` | OnApplicationQuitAsObservable() |  | 
| `void` | Post(`Action<Object>` action, `Object` state) | Dispatch Asyncrhonous action. | 
| `void` | RegisterUnhandledExceptionCallback(`Action<Exception>` exceptionCallback) |  | 
| `void` | Send(`Action<Object>` action, `Object` state) | Dispatch Synchronous action if possible. | 
| `void` | SendStartCoroutine(`IEnumerator` routine) | ThreadSafe StartCoroutine. | 
| `Coroutine` | StartCoroutine(`IEnumerator` routine) |  | 
| `void` | StartEndOfFrameMicroCoroutine(`IEnumerator` routine) |  | 
| `void` | StartFixedUpdateMicroCoroutine(`IEnumerator` routine) |  | 
| `void` | StartUpdateMicroCoroutine(`IEnumerator` routine) |  | 
| `void` | UnsafeSend(`Action` action) | Run Synchronous action. | 
| `void` | UnsafeSend(`Action<T>` action, `T` state) | Run Synchronous action. | 
| `IObservable<Unit>` | UpdateAsObservable() |  | 


## `MainThreadDispatchType`

```csharp
public enum UniRx.MainThreadDispatchType
    : Enum, IComparable, IFormattable, IConvertible

```

Enum

| Value | Name | Summary | 
| --- | --- | --- | 
| `0` | Update | yield return null | 
| `1` | FixedUpdate |  | 
| `2` | EndOfFrame |  | 
| `3` | GameObjectUpdate |  | 
| `4` | LateUpdate |  | 
| `5` | AfterUpdate | [Obsolete]Same as Update | 


## `MessageBroker`

In-Memory PubSub filtered by Type.
```csharp
public class UniRx.MessageBroker
    : IMessageBroker, IMessagePublisher, IMessageReceiver, IDisposable

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | Dispose() |  | 
| `void` | Publish(`T` message) |  | 
| `IObservable<T>` | Receive() |  | 


Static Fields

| Type | Name | Summary | 
| --- | --- | --- | 
| `IMessageBroker` | Default | MessageBroker in Global scope. | 


## `MultilineReactivePropertyAttribute`

Enables multiline input field for StringReactiveProperty. Default line is 3.
```csharp
public class UniRx.MultilineReactivePropertyAttribute
    : PropertyAttribute, _Attribute

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Int32` | Lines |  | 


## `MultipleAssignmentDisposable`

```csharp
public class UniRx.MultipleAssignmentDisposable
    : IDisposable, ICancelable

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `IDisposable` | Disposable |  | 
| `Boolean` | IsDisposed |  | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | Dispose() |  | 


## `Notification`

Provides a set of static methods for constructing notifications.
```csharp
public static class UniRx.Notification

```

Static Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Notification<T>` | CreateOnCompleted() |  | 
| `Notification<T>` | CreateOnError(`Exception` error) |  | 
| `Notification<T>` | CreateOnNext(`T` value) |  | 


## `Notification<T>`

Represents a notification to an observer.
```csharp
public abstract class UniRx.Notification<T>
    : IEquatable<Notification<T>>

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Exception` | Exception | Returns the exception of an OnError notification or returns null. | 
| `Boolean` | HasValue | Returns a value that indicates whether the notification has a value. | 
| `NotificationKind` | Kind | Gets the kind of notification that is represented. | 
| `T` | Value | Returns the value of an OnNext notification or throws an exception. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | Accept(`IObserver<T>` observer) | Invokes the observer's method corresponding to the notification. | 
| `TResult` | Accept(`IObserver<T, TResult>` observer) | Invokes the observer's method corresponding to the notification. | 
| `void` | Accept(`Action<T>` onNext, `Action<Exception>` onError, `Action` onCompleted) | Invokes the observer's method corresponding to the notification. | 
| `TResult` | Accept(`Func<T, TResult>` onNext, `Func<Exception, TResult>` onError, `Func<TResult>` onCompleted) | Invokes the observer's method corresponding to the notification. | 
| `Boolean` | Equals(`Notification<T>` other) | Determines whether the current Notification<T> object has the same observer message payload as a specified Notification<T> value. | 
| `Boolean` | Equals(`Object` obj) | Determines whether the current Notification<T> object has the same observer message payload as a specified Notification<T> value. | 
| `IObservable<T>` | ToObservable() | Returns an observable sequence with a single notification, using the immediate scheduler. | 
| `IObservable<T>` | ToObservable(`IScheduler` scheduler) | Returns an observable sequence with a single notification, using the immediate scheduler. | 


## `NotificationKind`

Indicates the type of a notification.
```csharp
public enum UniRx.NotificationKind
    : Enum, IComparable, IFormattable, IConvertible

```

Enum

| Value | Name | Summary | 
| --- | --- | --- | 
| `0` | OnNext | Represents an OnNext notification. | 
| `1` | OnError | Represents an OnError notification. | 
| `2` | OnCompleted | Represents an OnCompleted notification. | 


## `Observable`

```csharp
public static class UniRx.Observable

```

Static Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `IObservable<TSource>` | Aggregate(this `IObservable<TSource>` source, `Func<TSource, TSource, TSource>` accumulator) |  | 
| `IObservable<TAccumulate>` | Aggregate(this `IObservable<TSource>` source, `TAccumulate` seed, `Func<TAccumulate, TSource, TAccumulate>` accumulator) |  | 
| `IObservable<TResult>` | Aggregate(this `IObservable<TSource>` source, `TAccumulate` seed, `Func<TAccumulate, TSource, TAccumulate>` accumulator, `Func<TAccumulate, TResult>` resultSelector) |  | 
| `IObservable<T>` | Amb(`IObservable`1[]` sources) |  | 
| `IObservable<T>` | Amb(`IEnumerable<IObservable<T>>` sources) |  | 
| `IObservable<T>` | Amb(this `IObservable<T>` source, `IObservable<T>` second) |  | 
| `IObservable<T>` | AsObservable(this `IObservable<T>` source) |  | 
| `IObservable<Unit>` | AsSingleUnitObservable(this `IObservable<T>` source) |  | 
| `IObservable<Unit>` | AsUnitObservable(this `IObservable<T>` source) |  | 
| `IObservable<IList<T>>` | BatchFrame(this `IObservable<T>` source) | Wait command in during target frame counts. Default raise same frame of end(frameCount = 0, frameCountType = EndOfFrame). | 
| `IObservable<IList<T>>` | BatchFrame(this `IObservable<T>` source, `Int32` frameCount, `FrameCountType` frameCountType) | Wait command in during target frame counts. Default raise same frame of end(frameCount = 0, frameCountType = EndOfFrame). | 
| `IObservable<Unit>` | BatchFrame(this `IObservable<Unit>` source) | Wait command in during target frame counts. Default raise same frame of end(frameCount = 0, frameCountType = EndOfFrame). | 
| `IObservable<Unit>` | BatchFrame(this `IObservable<Unit>` source, `Int32` frameCount, `FrameCountType` frameCountType) | Wait command in during target frame counts. Default raise same frame of end(frameCount = 0, frameCountType = EndOfFrame). | 
| `IObservable<IList<T>>` | Buffer(this `IObservable<T>` source, `Int32` count) |  | 
| `IObservable<IList<T>>` | Buffer(this `IObservable<T>` source, `Int32` count, `Int32` skip) |  | 
| `IObservable<IList<T>>` | Buffer(this `IObservable<T>` source, `TimeSpan` timeSpan) |  | 
| `IObservable<IList<T>>` | Buffer(this `IObservable<T>` source, `TimeSpan` timeSpan, `IScheduler` scheduler) |  | 
| `IObservable<IList<T>>` | Buffer(this `IObservable<T>` source, `TimeSpan` timeSpan, `Int32` count) |  | 
| `IObservable<IList<T>>` | Buffer(this `IObservable<T>` source, `TimeSpan` timeSpan, `Int32` count, `IScheduler` scheduler) |  | 
| `IObservable<IList<T>>` | Buffer(this `IObservable<T>` source, `TimeSpan` timeSpan, `TimeSpan` timeShift) |  | 
| `IObservable<IList<T>>` | Buffer(this `IObservable<T>` source, `TimeSpan` timeSpan, `TimeSpan` timeShift, `IScheduler` scheduler) |  | 
| `IObservable<IList<TSource>>` | Buffer(this `IObservable<TSource>` source, `IObservable<TWindowBoundary>` windowBoundaries) |  | 
| `IObservable<TResult>` | Cast(this `IObservable<TSource>` source) |  | 
| `IObservable<TResult>` | Cast(this `IObservable<TSource>` source, `TResult` witness) |  | 
| `IObservable<T>` | Catch(this `IObservable<T>` source, `Func<TException, IObservable<T>>` errorHandler) |  | 
| `IObservable<TSource>` | Catch(this `IEnumerable<IObservable<TSource>>` sources) |  | 
| `IObservable<TSource>` | CatchIgnore(this `IObservable<TSource>` source) |  | 
| `IObservable<TSource>` | CatchIgnore(this `IObservable<TSource>` source, `Action<TException>` errorAction) |  | 
| `IObservable<TR>` | CombineLatest(this `IObservable<T1>` source1, `IObservable<T2>` source2, `IObservable<T3>` source3, `IObservable<T4>` source4, `IObservable<T5>` source5, `IObservable<T6>` source6, `IObservable<T7>` source7, `CombineLatestFunc<T1, T2, T3, T4, T5, T6, T7, TR>` resultSelector) |  | 
| `IObservable<TResult>` | CombineLatest(this `IObservable<TLeft>` left, `IObservable<TRight>` right, `Func<TLeft, TRight, TResult>` selector) |  | 
| `IObservable<IList<T>>` | CombineLatest(this `IEnumerable<IObservable<T>>` sources) |  | 
| `IObservable<IList<TSource>>` | CombineLatest(`IObservable`1[]` sources) |  | 
| `IObservable<TR>` | CombineLatest(this `IObservable<T1>` source1, `IObservable<T2>` source2, `IObservable<T3>` source3, `CombineLatestFunc<T1, T2, T3, TR>` resultSelector) |  | 
| `IObservable<TR>` | CombineLatest(this `IObservable<T1>` source1, `IObservable<T2>` source2, `IObservable<T3>` source3, `IObservable<T4>` source4, `CombineLatestFunc<T1, T2, T3, T4, TR>` resultSelector) |  | 
| `IObservable<TR>` | CombineLatest(this `IObservable<T1>` source1, `IObservable<T2>` source2, `IObservable<T3>` source3, `IObservable<T4>` source4, `IObservable<T5>` source5, `CombineLatestFunc<T1, T2, T3, T4, T5, TR>` resultSelector) |  | 
| `IObservable<TR>` | CombineLatest(this `IObservable<T1>` source1, `IObservable<T2>` source2, `IObservable<T3>` source3, `IObservable<T4>` source4, `IObservable<T5>` source5, `IObservable<T6>` source6, `CombineLatestFunc<T1, T2, T3, T4, T5, T6, TR>` resultSelector) |  | 
| `IObservable<TSource>` | Concat(`IObservable`1[]` sources) |  | 
| `IObservable<TSource>` | Concat(this `IEnumerable<IObservable<TSource>>` sources) |  | 
| `IObservable<TSource>` | Concat(this `IObservable<IObservable<TSource>>` sources) |  | 
| `IObservable<TSource>` | Concat(this `IObservable<TSource>` first, `IObservable`1[]` seconds) |  | 
| `IObservable<TR>` | ContinueWith(this `IObservable<T>` source, `IObservable<TR>` other) |  | 
| `IObservable<TR>` | ContinueWith(this `IObservable<T>` source, `Func<T, IObservable<TR>>` selector) |  | 
| `IObservable<T>` | Create(`Func<IObserver<T>, IDisposable>` subscribe) |  | 
| `IObservable<T>` | Create(`Func<IObserver<T>, IDisposable>` subscribe, `Boolean` isRequiredSubscribeOnCurrentThread) |  | 
| `IObservable<T>` | CreateSafe(`Func<IObserver<T>, IDisposable>` subscribe) |  | 
| `IObservable<T>` | CreateSafe(`Func<IObserver<T>, IDisposable>` subscribe, `Boolean` isRequiredSubscribeOnCurrentThread) |  | 
| `IObservable<T>` | CreateWithState(`TState` state, `Func<TState, IObserver<T>, IDisposable>` subscribe) |  | 
| `IObservable<T>` | CreateWithState(`TState` state, `Func<TState, IObserver<T>, IDisposable>` subscribe, `Boolean` isRequiredSubscribeOnCurrentThread) |  | 
| `IObservable<T>` | DefaultIfEmpty(this `IObservable<T>` source) |  | 
| `IObservable<T>` | DefaultIfEmpty(this `IObservable<T>` source, `T` defaultValue) |  | 
| `IObservable<T>` | Defer(`Func<IObservable<T>>` observableFactory) |  | 
| `IObservable<T>` | Delay(this `IObservable<T>` source, `TimeSpan` dueTime) |  | 
| `IObservable<TSource>` | Delay(this `IObservable<TSource>` source, `TimeSpan` dueTime, `IScheduler` scheduler) |  | 
| `IObservable<T>` | DelayFrame(this `IObservable<T>` source, `Int32` frameCount, `FrameCountType` frameCountType = Update) |  | 
| `IObservable<T>` | DelayFrameSubscription(this `IObservable<T>` source, `Int32` frameCount, `FrameCountType` frameCountType = Update) |  | 
| `IObservable<T>` | DelaySubscription(this `IObservable<T>` source, `TimeSpan` dueTime) |  | 
| `IObservable<T>` | DelaySubscription(this `IObservable<T>` source, `TimeSpan` dueTime, `IScheduler` scheduler) |  | 
| `IObservable<T>` | DelaySubscription(this `IObservable<T>` source, `DateTimeOffset` dueTime) |  | 
| `IObservable<T>` | DelaySubscription(this `IObservable<T>` source, `DateTimeOffset` dueTime, `IScheduler` scheduler) |  | 
| `IObservable<T>` | Dematerialize(this `IObservable<Notification<T>>` source) |  | 
| `IObservable<TSource>` | Distinct(this `IObservable<TSource>` source) |  | 
| `IObservable<TSource>` | Distinct(this `IObservable<TSource>` source, `IEqualityComparer<TSource>` comparer) |  | 
| `IObservable<TSource>` | Distinct(this `IObservable<TSource>` source, `Func<TSource, TKey>` keySelector) |  | 
| `IObservable<TSource>` | Distinct(this `IObservable<TSource>` source, `Func<TSource, TKey>` keySelector, `IEqualityComparer<TKey>` comparer) |  | 
| `IObservable<T>` | DistinctUntilChanged(this `IObservable<T>` source) |  | 
| `IObservable<T>` | DistinctUntilChanged(this `IObservable<T>` source, `IEqualityComparer<T>` comparer) |  | 
| `IObservable<T>` | DistinctUntilChanged(this `IObservable<T>` source, `Func<T, TKey>` keySelector) |  | 
| `IObservable<T>` | DistinctUntilChanged(this `IObservable<T>` source, `Func<T, TKey>` keySelector, `IEqualityComparer<TKey>` comparer) |  | 
| `IObservable<T>` | Do(this `IObservable<T>` source, `IObserver<T>` observer) |  | 
| `IObservable<T>` | Do(this `IObservable<T>` source, `Action<T>` onNext) |  | 
| `IObservable<T>` | Do(this `IObservable<T>` source, `Action<T>` onNext, `Action<Exception>` onError) |  | 
| `IObservable<T>` | Do(this `IObservable<T>` source, `Action<T>` onNext, `Action` onCompleted) |  | 
| `IObservable<T>` | Do(this `IObservable<T>` source, `Action<T>` onNext, `Action<Exception>` onError, `Action` onCompleted) |  | 
| `IObservable<T>` | DoOnCancel(this `IObservable<T>` source, `Action` onCancel) |  | 
| `IObservable<T>` | DoOnCompleted(this `IObservable<T>` source, `Action` onCompleted) |  | 
| `IObservable<T>` | DoOnError(this `IObservable<T>` source, `Action<Exception>` onError) |  | 
| `IObservable<T>` | DoOnSubscribe(this `IObservable<T>` source, `Action` onSubscribe) |  | 
| `IObservable<T>` | DoOnTerminate(this `IObservable<T>` source, `Action` onTerminate) |  | 
| `IObservable<T>` | Empty() |  | 
| `IObservable<T>` | Empty(`IScheduler` scheduler) |  | 
| `IObservable<T>` | Empty(`T` witness) |  | 
| `IObservable<T>` | Empty(`IScheduler` scheduler, `T` witness) |  | 
| `IObservable<Boolean>` | EveryApplicationFocus() |  | 
| `IObservable<Boolean>` | EveryApplicationPause() |  | 
| `IObservable<Int64>` | EveryEndOfFrame() |  | 
| `IObservable<Int64>` | EveryFixedUpdate() |  | 
| `IObservable<Int64>` | EveryGameObjectUpdate() | EveryGameObjectUpdate calls from MainThreadDispatcher's Update. | 
| `IObservable<Int64>` | EveryLateUpdate() | EveryLateUpdate calls from MainThreadDispatcher's OnLateUpdate. | 
| `IObservable<Int64>` | EveryUpdate() | EveryUpdate calls coroutine's yield return null timing. It is after all Update and before LateUpdate. | 
| `IObservable<T>` | Finally(this `IObservable<T>` source, `Action` finallyAction) |  | 
| `IObservable<T>` | First(this `IObservable<T>` source) |  | 
| `IObservable<T>` | First(this `IObservable<T>` source, `Func<T, Boolean>` predicate) |  | 
| `IObservable<T>` | FirstOrDefault(this `IObservable<T>` source) |  | 
| `IObservable<T>` | FirstOrDefault(this `IObservable<T>` source, `Func<T, Boolean>` predicate) |  | 
| `IObservable<Unit>` | ForEachAsync(this `IObservable<T>` source, `Action<T>` onNext) |  | 
| `IObservable<Unit>` | ForEachAsync(this `IObservable<T>` source, `Action<T, Int32>` onNext) |  | 
| `IObservable<FrameInterval<T>>` | FrameInterval(this `IObservable<T>` source) |  | 
| `IObservable<TimeInterval<T>>` | FrameTimeInterval(this `IObservable<T>` source, `Boolean` ignoreTimeScale = False) |  | 
| `Func<IObservable<TResult>>` | FromAsyncPattern(`Func<AsyncCallback, Object, IAsyncResult>` begin, `Func<IAsyncResult, TResult>` end) |  | 
| `Func<T1, IObservable<TResult>>` | FromAsyncPattern(`Func<T1, AsyncCallback, Object, IAsyncResult>` begin, `Func<IAsyncResult, TResult>` end) |  | 
| `Func<T1, T2, IObservable<TResult>>` | FromAsyncPattern(`Func<T1, T2, AsyncCallback, Object, IAsyncResult>` begin, `Func<IAsyncResult, TResult>` end) |  | 
| `Func<IObservable<Unit>>` | FromAsyncPattern(`Func<AsyncCallback, Object, IAsyncResult>` begin, `Action<IAsyncResult>` end) |  | 
| `Func<T1, IObservable<Unit>>` | FromAsyncPattern(`Func<T1, AsyncCallback, Object, IAsyncResult>` begin, `Action<IAsyncResult>` end) |  | 
| `Func<T1, T2, IObservable<Unit>>` | FromAsyncPattern(`Func<T1, T2, AsyncCallback, Object, IAsyncResult>` begin, `Action<IAsyncResult>` end) |  | 
| `IObservable<Unit>` | FromCoroutine(`Func<IEnumerator>` coroutine, `Boolean` publishEveryYield = False) | From has no callback coroutine to IObservable. If publishEveryYield = true then publish OnNext every yield return else return once on enumeration completed. | 
| `IObservable<Unit>` | FromCoroutine(`Func<CancellationToken, IEnumerator>` coroutine, `Boolean` publishEveryYield = False) | From has no callback coroutine to IObservable. If publishEveryYield = true then publish OnNext every yield return else return once on enumeration completed. | 
| `IObservable<T>` | FromCoroutine(`Func<IObserver<T>, IEnumerator>` coroutine) | From has no callback coroutine to IObservable. If publishEveryYield = true then publish OnNext every yield return else return once on enumeration completed. | 
| `IObservable<T>` | FromCoroutine(`Func<IObserver<T>, CancellationToken, IEnumerator>` coroutine) | From has no callback coroutine to IObservable. If publishEveryYield = true then publish OnNext every yield return else return once on enumeration completed. | 
| `IObservable<T>` | FromCoroutineValue(`Func<IEnumerator>` coroutine, `Boolean` nullAsNextUpdate = True) |  | 
| `IObservable<T>` | FromCoroutineValue(`Func<CancellationToken, IEnumerator>` coroutine, `Boolean` nullAsNextUpdate = True) |  | 
| `IObservable<Unit>` | FromEvent(`Func<Action, TDelegate>` conversion, `Action<TDelegate>` addHandler, `Action<TDelegate>` removeHandler) |  | 
| `IObservable<TEventArgs>` | FromEvent(`Func<Action<TEventArgs>, TDelegate>` conversion, `Action<TDelegate>` addHandler, `Action<TDelegate>` removeHandler) |  | 
| `IObservable<Unit>` | FromEvent(`Action<Action>` addHandler, `Action<Action>` removeHandler) |  | 
| `IObservable<T>` | FromEvent(`Action<Action<T>>` addHandler, `Action<Action<T>>` removeHandler) |  | 
| `IObservable<EventPattern<TEventArgs>>` | FromEventPattern(`Func<EventHandler<TEventArgs>, TDelegate>` conversion, `Action<TDelegate>` addHandler, `Action<TDelegate>` removeHandler) |  | 
| `IObservable<Unit>` | FromMicroCoroutine(`Func<IEnumerator>` coroutine, `Boolean` publishEveryYield = False, `FrameCountType` frameCountType = Update) | MicroCoroutine is lightweight, fast coroutine dispatcher.  IEnumerator supports only yield return null.  If publishEveryYield = true then publish OnNext every yield return else return once on enumeration completed. | 
| `IObservable<Unit>` | FromMicroCoroutine(`Func<CancellationToken, IEnumerator>` coroutine, `Boolean` publishEveryYield = False, `FrameCountType` frameCountType = Update) | MicroCoroutine is lightweight, fast coroutine dispatcher.  IEnumerator supports only yield return null.  If publishEveryYield = true then publish OnNext every yield return else return once on enumeration completed. | 
| `IObservable<T>` | FromMicroCoroutine(`Func<IObserver<T>, IEnumerator>` coroutine, `FrameCountType` frameCountType = Update) | MicroCoroutine is lightweight, fast coroutine dispatcher.  IEnumerator supports only yield return null.  If publishEveryYield = true then publish OnNext every yield return else return once on enumeration completed. | 
| `IObservable<T>` | FromMicroCoroutine(`Func<IObserver<T>, CancellationToken, IEnumerator>` coroutine, `FrameCountType` frameCountType = Update) | MicroCoroutine is lightweight, fast coroutine dispatcher.  IEnumerator supports only yield return null.  If publishEveryYield = true then publish OnNext every yield return else return once on enumeration completed. | 
| `IObservable<IGroupedObservable<TKey, TSource>>` | GroupBy(this `IObservable<TSource>` source, `Func<TSource, TKey>` keySelector) |  | 
| `IObservable<IGroupedObservable<TKey, TSource>>` | GroupBy(this `IObservable<TSource>` source, `Func<TSource, TKey>` keySelector, `IEqualityComparer<TKey>` comparer) |  | 
| `IObservable<IGroupedObservable<TKey, TElement>>` | GroupBy(this `IObservable<TSource>` source, `Func<TSource, TKey>` keySelector, `Func<TSource, TElement>` elementSelector) |  | 
| `IObservable<IGroupedObservable<TKey, TElement>>` | GroupBy(this `IObservable<TSource>` source, `Func<TSource, TKey>` keySelector, `Func<TSource, TElement>` elementSelector, `IEqualityComparer<TKey>` comparer) |  | 
| `IObservable<IGroupedObservable<TKey, TSource>>` | GroupBy(this `IObservable<TSource>` source, `Func<TSource, TKey>` keySelector, `Int32` capacity) |  | 
| `IObservable<IGroupedObservable<TKey, TSource>>` | GroupBy(this `IObservable<TSource>` source, `Func<TSource, TKey>` keySelector, `Int32` capacity, `IEqualityComparer<TKey>` comparer) |  | 
| `IObservable<IGroupedObservable<TKey, TElement>>` | GroupBy(this `IObservable<TSource>` source, `Func<TSource, TKey>` keySelector, `Func<TSource, TElement>` elementSelector, `Int32` capacity) |  | 
| `IObservable<IGroupedObservable<TKey, TElement>>` | GroupBy(this `IObservable<TSource>` source, `Func<TSource, TKey>` keySelector, `Func<TSource, TElement>` elementSelector, `Int32` capacity, `IEqualityComparer<TKey>` comparer) |  | 
| `IObservable<T>` | IgnoreElements(this `IObservable<T>` source) |  | 
| `IObservable<Int64>` | Interval(`TimeSpan` period) |  | 
| `IObservable<Int64>` | Interval(`TimeSpan` period, `IScheduler` scheduler) |  | 
| `IObservable<Int64>` | IntervalFrame(`Int32` intervalFrameCount, `FrameCountType` frameCountType = Update) |  | 
| `IObservable<T>` | Last(this `IObservable<T>` source) |  | 
| `IObservable<T>` | Last(this `IObservable<T>` source, `Func<T, Boolean>` predicate) |  | 
| `IObservable<T>` | LastOrDefault(this `IObservable<T>` source) |  | 
| `IObservable<T>` | LastOrDefault(this `IObservable<T>` source, `Func<T, Boolean>` predicate) |  | 
| `IObservable<Notification<T>>` | Materialize(this `IObservable<T>` source) |  | 
| `IObservable<TSource>` | Merge(this `IEnumerable<IObservable<TSource>>` sources) |  | 
| `IObservable<TSource>` | Merge(this `IEnumerable<IObservable<TSource>>` sources, `IScheduler` scheduler) |  | 
| `IObservable<TSource>` | Merge(this `IEnumerable<IObservable<TSource>>` sources, `Int32` maxConcurrent) |  | 
| `IObservable<TSource>` | Merge(this `IEnumerable<IObservable<TSource>>` sources, `Int32` maxConcurrent, `IScheduler` scheduler) |  | 
| `IObservable<TSource>` | Merge(`IObservable`1[]` sources) |  | 
| `IObservable<TSource>` | Merge(`IScheduler` scheduler, `IObservable`1[]` sources) |  | 
| `IObservable<T>` | Merge(this `IObservable<T>` first, `IObservable`1[]` seconds) |  | 
| `IObservable<T>` | Merge(this `IObservable<T>` first, `IObservable<T>` second, `IScheduler` scheduler) |  | 
| `IObservable<T>` | Merge(this `IObservable<IObservable<T>>` sources) |  | 
| `IObservable<T>` | Merge(this `IObservable<IObservable<T>>` sources, `Int32` maxConcurrent) |  | 
| `IConnectableObservable<T>` | Multicast(this `IObservable<T>` source, `ISubject<T>` subject) |  | 
| `IObservable<T>` | Never() |  | 
| `IObservable<T>` | Never(`T` witness) |  | 
| `IObservable<Unit>` | NextFrame(`FrameCountType` frameCountType = Update) |  | 
| `IObservable<T>` | ObserveOn(this `IObservable<T>` source, `IScheduler` scheduler) |  | 
| `IObservable<T>` | ObserveOnMainThread(this `IObservable<T>` source) |  | 
| `IObservable<T>` | ObserveOnMainThread(this `IObservable<T>` source, `MainThreadDispatchType` dispatchType) |  | 
| `IObservable<TResult>` | OfType(this `IObservable<TSource>` source) |  | 
| `IObservable<TResult>` | OfType(this `IObservable<TSource>` source, `TResult` witness) |  | 
| `IObservable<Unit>` | OnceApplicationQuit() | publish OnNext(Unit) and OnCompleted() on application quit. | 
| `IObservable<TSource>` | OnErrorRetry(this `IObservable<TSource>` source) |  | 
| `IObservable<TSource>` | OnErrorRetry(this `IObservable<TSource>` source, `Action<TException>` onError) |  | 
| `IObservable<TSource>` | OnErrorRetry(this `IObservable<TSource>` source, `Action<TException>` onError, `TimeSpan` delay) |  | 
| `IObservable<TSource>` | OnErrorRetry(this `IObservable<TSource>` source, `Action<TException>` onError, `Int32` retryCount) |  | 
| `IObservable<TSource>` | OnErrorRetry(this `IObservable<TSource>` source, `Action<TException>` onError, `Int32` retryCount, `TimeSpan` delay) |  | 
| `IObservable<TSource>` | OnErrorRetry(this `IObservable<TSource>` source, `Action<TException>` onError, `Int32` retryCount, `TimeSpan` delay, `IScheduler` delayScheduler) |  | 
| `IObservable<Pair<T>>` | Pairwise(this `IObservable<T>` source) |  | 
| `IObservable<TR>` | Pairwise(this `IObservable<T>` source, `Func<T, T, TR>` selector) |  | 
| `IConnectableObservable<T>` | Publish(this `IObservable<T>` source) |  | 
| `IConnectableObservable<T>` | Publish(this `IObservable<T>` source, `T` initialValue) |  | 
| `IConnectableObservable<T>` | PublishLast(this `IObservable<T>` source) |  | 
| `IObservable<Int32>` | Range(`Int32` start, `Int32` count) |  | 
| `IObservable<Int32>` | Range(`Int32` start, `Int32` count, `IScheduler` scheduler) |  | 
| `IObservable<T>` | RefCount(this `IConnectableObservable<T>` source) |  | 
| `IObservable<T>` | Repeat(`T` value) |  | 
| `IObservable<T>` | Repeat(`T` value, `IScheduler` scheduler) |  | 
| `IObservable<T>` | Repeat(`T` value, `Int32` repeatCount) |  | 
| `IObservable<T>` | Repeat(`T` value, `Int32` repeatCount, `IScheduler` scheduler) |  | 
| `IObservable<T>` | Repeat(this `IObservable<T>` source) |  | 
| `IObservable<T>` | RepeatSafe(this `IObservable<T>` source) |  | 
| `IObservable<T>` | RepeatUntilDestroy(this `IObservable<T>` source, `GameObject` target) |  | 
| `IObservable<T>` | RepeatUntilDestroy(this `IObservable<T>` source, `Component` target) |  | 
| `IObservable<T>` | RepeatUntilDisable(this `IObservable<T>` source, `GameObject` target) |  | 
| `IObservable<T>` | RepeatUntilDisable(this `IObservable<T>` source, `Component` target) |  | 
| `IConnectableObservable<T>` | Replay(this `IObservable<T>` source) |  | 
| `IConnectableObservable<T>` | Replay(this `IObservable<T>` source, `IScheduler` scheduler) |  | 
| `IConnectableObservable<T>` | Replay(this `IObservable<T>` source, `Int32` bufferSize) |  | 
| `IConnectableObservable<T>` | Replay(this `IObservable<T>` source, `Int32` bufferSize, `IScheduler` scheduler) |  | 
| `IConnectableObservable<T>` | Replay(this `IObservable<T>` source, `TimeSpan` window) |  | 
| `IConnectableObservable<T>` | Replay(this `IObservable<T>` source, `TimeSpan` window, `IScheduler` scheduler) |  | 
| `IConnectableObservable<T>` | Replay(this `IObservable<T>` source, `Int32` bufferSize, `TimeSpan` window, `IScheduler` scheduler) |  | 
| `IObservable<TSource>` | Retry(this `IObservable<TSource>` source) |  | 
| `IObservable<TSource>` | Retry(this `IObservable<TSource>` source, `Int32` retryCount) |  | 
| `IObservable<T>` | Return(`T` value) | Return single sequence Immediately, optimized for Unit(no allocate memory). | 
| `IObservable<T>` | Return(`T` value, `IScheduler` scheduler) | Return single sequence Immediately, optimized for Unit(no allocate memory). | 
| `IObservable<Unit>` | Return(`Unit` value) | Return single sequence Immediately, optimized for Unit(no allocate memory). | 
| `IObservable<Boolean>` | Return(`Boolean` value) | Return single sequence Immediately, optimized for Unit(no allocate memory). | 
| `IObservable<Unit>` | ReturnUnit() | Same as Observable.Return(Unit.Default); but no allocate memory. | 
| `IObservable<T>` | Sample(this `IObservable<T>` source, `TimeSpan` interval, `IScheduler` scheduler) |  | 
| `IObservable<T>` | Sample(this `IObservable<T>` source, `TimeSpan` interval) |  | 
| `IObservable<T>` | SampleFrame(this `IObservable<T>` source, `Int32` frameCount, `FrameCountType` frameCountType = Update) |  | 
| `IObservable<TSource>` | Scan(this `IObservable<TSource>` source, `Func<TSource, TSource, TSource>` accumulator) |  | 
| `IObservable<TAccumulate>` | Scan(this `IObservable<TSource>` source, `TAccumulate` seed, `Func<TAccumulate, TSource, TAccumulate>` accumulator) |  | 
| `IObservable<TR>` | Select(this `IObservable<T>` source, `Func<T, TR>` selector) |  | 
| `IObservable<TR>` | Select(this `IObservable<T>` source, `Func<T, Int32, TR>` selector) |  | 
| `IObservable<Unit>` | SelectMany(this `IObservable<T>` source, `IEnumerator` coroutine, `Boolean` publishEveryYield = False) |  | 
| `IObservable<Unit>` | SelectMany(this `IObservable<T>` source, `Func<IEnumerator>` selector, `Boolean` publishEveryYield = False) |  | 
| `IObservable<Unit>` | SelectMany(this `IObservable<T>` source, `Func<T, IEnumerator>` selector) |  | 
| `IObservable<TR>` | SelectMany(this `IObservable<T>` source, `IObservable<TR>` other) |  | 
| `IObservable<TR>` | SelectMany(this `IObservable<T>` source, `Func<T, IObservable<TR>>` selector) |  | 
| `IObservable<TResult>` | SelectMany(this `IObservable<TSource>` source, `Func<TSource, Int32, IObservable<TResult>>` selector) |  | 
| `IObservable<TR>` | SelectMany(this `IObservable<T>` source, `Func<T, IObservable<TC>>` collectionSelector, `Func<T, TC, TR>` resultSelector) |  | 
| `IObservable<TResult>` | SelectMany(this `IObservable<TSource>` source, `Func<TSource, Int32, IObservable<TCollection>>` collectionSelector, `Func<TSource, Int32, TCollection, Int32, TResult>` resultSelector) |  | 
| `IObservable<TResult>` | SelectMany(this `IObservable<TSource>` source, `Func<TSource, IEnumerable<TResult>>` selector) |  | 
| `IObservable<TResult>` | SelectMany(this `IObservable<TSource>` source, `Func<TSource, Int32, IEnumerable<TResult>>` selector) |  | 
| `IObservable<TResult>` | SelectMany(this `IObservable<TSource>` source, `Func<TSource, IEnumerable<TCollection>>` collectionSelector, `Func<TSource, TCollection, TResult>` resultSelector) |  | 
| `IObservable<TResult>` | SelectMany(this `IObservable<TSource>` source, `Func<TSource, Int32, IEnumerable<TCollection>>` collectionSelector, `Func<TSource, Int32, TCollection, Int32, TResult>` resultSelector) |  | 
| `IObservable<T>` | Share(this `IObservable<T>` source) |  | 
| `IObservable<T>` | Single(this `IObservable<T>` source) |  | 
| `IObservable<T>` | Single(this `IObservable<T>` source, `Func<T, Boolean>` predicate) |  | 
| `IObservable<T>` | SingleOrDefault(this `IObservable<T>` source) |  | 
| `IObservable<T>` | SingleOrDefault(this `IObservable<T>` source, `Func<T, Boolean>` predicate) |  | 
| `IObservable<T>` | Skip(this `IObservable<T>` source, `Int32` count) |  | 
| `IObservable<T>` | Skip(this `IObservable<T>` source, `TimeSpan` duration) |  | 
| `IObservable<T>` | Skip(this `IObservable<T>` source, `TimeSpan` duration, `IScheduler` scheduler) |  | 
| `IObservable<T>` | SkipUntil(this `IObservable<T>` source, `IObservable<TOther>` other) |  | 
| `IObservable<T>` | SkipWhile(this `IObservable<T>` source, `Func<T, Boolean>` predicate) |  | 
| `IObservable<T>` | SkipWhile(this `IObservable<T>` source, `Func<T, Int32, Boolean>` predicate) |  | 
| `IObservable<T>` | Start(`Func<T>` function) |  | 
| `IObservable<T>` | Start(`Func<T>` function, `TimeSpan` timeSpan) |  | 
| `IObservable<T>` | Start(`Func<T>` function, `IScheduler` scheduler) |  | 
| `IObservable<T>` | Start(`Func<T>` function, `TimeSpan` timeSpan, `IScheduler` scheduler) |  | 
| `IObservable<Unit>` | Start(`Action` action) |  | 
| `IObservable<Unit>` | Start(`Action` action, `TimeSpan` timeSpan) |  | 
| `IObservable<Unit>` | Start(`Action` action, `IScheduler` scheduler) |  | 
| `IObservable<Unit>` | Start(`Action` action, `TimeSpan` timeSpan, `IScheduler` scheduler) |  | 
| `Coroutine` | StartAsCoroutine(this `IObservable<T>` source, `Action<T>` onResult, `Action<Exception>` onError, `CancellationToken` cancel = null) |  | 
| `Coroutine` | StartAsCoroutine(this `IObservable<T>` source, `CancellationToken` cancel = null) |  | 
| `Coroutine` | StartAsCoroutine(this `IObservable<T>` source, `Action<T>` onResult, `CancellationToken` cancel = null) |  | 
| `Coroutine` | StartAsCoroutine(this `IObservable<T>` source, `Action<Exception>` onError, `CancellationToken` cancel = null) |  | 
| `IObservable<T>` | StartWith(this `IObservable<T>` source, `T` value) |  | 
| `IObservable<T>` | StartWith(this `IObservable<T>` source, `Func<T>` valueFactory) |  | 
| `IObservable<T>` | StartWith(this `IObservable<T>` source, `T[]` values) |  | 
| `IObservable<T>` | StartWith(this `IObservable<T>` source, `IEnumerable<T>` values) |  | 
| `IObservable<T>` | StartWith(this `IObservable<T>` source, `IScheduler` scheduler, `T` value) |  | 
| `IObservable<T>` | StartWith(this `IObservable<T>` source, `IScheduler` scheduler, `IEnumerable<T>` values) |  | 
| `IObservable<T>` | StartWith(this `IObservable<T>` source, `IScheduler` scheduler, `T[]` values) |  | 
| `IObservable<T>` | SubscribeOn(this `IObservable<T>` source, `IScheduler` scheduler) |  | 
| `IObservable<T>` | SubscribeOnMainThread(this `IObservable<T>` source) |  | 
| `IObservable<T>` | Switch(this `IObservable<IObservable<T>>` sources) |  | 
| `IObservable<T>` | Synchronize(this `IObservable<T>` source) |  | 
| `IObservable<T>` | Synchronize(this `IObservable<T>` source, `Object` gate) |  | 
| `IObservable<T>` | Take(this `IObservable<T>` source, `Int32` count) |  | 
| `IObservable<T>` | Take(this `IObservable<T>` source, `TimeSpan` duration) |  | 
| `IObservable<T>` | Take(this `IObservable<T>` source, `TimeSpan` duration, `IScheduler` scheduler) |  | 
| `IObservable<T>` | TakeLast(this `IObservable<T>` source, `TimeSpan` duration, `IScheduler` scheduler) |  | 
| `IObservable<T>` | TakeLast(this `IObservable<T>` source, `Int32` count) |  | 
| `IObservable<T>` | TakeLast(this `IObservable<T>` source, `TimeSpan` duration) |  | 
| `IObservable<T>` | TakeUntil(this `IObservable<T>` source, `IObservable<TOther>` other) |  | 
| `IObservable<T>` | TakeUntilDestroy(this `IObservable<T>` source, `Component` target) |  | 
| `IObservable<T>` | TakeUntilDestroy(this `IObservable<T>` source, `GameObject` target) |  | 
| `IObservable<T>` | TakeUntilDisable(this `IObservable<T>` source, `Component` target) |  | 
| `IObservable<T>` | TakeUntilDisable(this `IObservable<T>` source, `GameObject` target) |  | 
| `IObservable<T>` | TakeWhile(this `IObservable<T>` source, `Func<T, Boolean>` predicate) |  | 
| `IObservable<T>` | TakeWhile(this `IObservable<T>` source, `Func<T, Int32, Boolean>` predicate) |  | 
| `IObservable<TSource>` | Throttle(this `IObservable<TSource>` source, `TimeSpan` dueTime) |  | 
| `IObservable<TSource>` | Throttle(this `IObservable<TSource>` source, `TimeSpan` dueTime, `IScheduler` scheduler) |  | 
| `IObservable<TSource>` | ThrottleFirst(this `IObservable<TSource>` source, `TimeSpan` dueTime) |  | 
| `IObservable<TSource>` | ThrottleFirst(this `IObservable<TSource>` source, `TimeSpan` dueTime, `IScheduler` scheduler) |  | 
| `IObservable<TSource>` | ThrottleFirstFrame(this `IObservable<TSource>` source, `Int32` frameCount, `FrameCountType` frameCountType = Update) |  | 
| `IObservable<TSource>` | ThrottleFrame(this `IObservable<TSource>` source, `Int32` frameCount, `FrameCountType` frameCountType = Update) |  | 
| `IObservable<T>` | Throw(`Exception` error) |  | 
| `IObservable<T>` | Throw(`Exception` error, `T` witness) |  | 
| `IObservable<T>` | Throw(`Exception` error, `IScheduler` scheduler) |  | 
| `IObservable<T>` | Throw(`Exception` error, `IScheduler` scheduler, `T` witness) |  | 
| `IObservable<TimeInterval<TSource>>` | TimeInterval(this `IObservable<TSource>` source) |  | 
| `IObservable<TimeInterval<TSource>>` | TimeInterval(this `IObservable<TSource>` source, `IScheduler` scheduler) |  | 
| `IObservable<T>` | Timeout(this `IObservable<T>` source, `TimeSpan` dueTime) |  | 
| `IObservable<T>` | Timeout(this `IObservable<T>` source, `TimeSpan` dueTime, `IScheduler` scheduler) |  | 
| `IObservable<T>` | Timeout(this `IObservable<T>` source, `DateTimeOffset` dueTime) |  | 
| `IObservable<T>` | Timeout(this `IObservable<T>` source, `DateTimeOffset` dueTime, `IScheduler` scheduler) |  | 
| `IObservable<T>` | TimeoutFrame(this `IObservable<T>` source, `Int32` frameCount, `FrameCountType` frameCountType = Update) |  | 
| `IObservable<Int64>` | Timer(`TimeSpan` dueTime) |  | 
| `IObservable<Int64>` | Timer(`DateTimeOffset` dueTime) |  | 
| `IObservable<Int64>` | Timer(`TimeSpan` dueTime, `TimeSpan` period) |  | 
| `IObservable<Int64>` | Timer(`DateTimeOffset` dueTime, `TimeSpan` period) |  | 
| `IObservable<Int64>` | Timer(`TimeSpan` dueTime, `IScheduler` scheduler) |  | 
| `IObservable<Int64>` | Timer(`DateTimeOffset` dueTime, `IScheduler` scheduler) |  | 
| `IObservable<Int64>` | Timer(`TimeSpan` dueTime, `TimeSpan` period, `IScheduler` scheduler) |  | 
| `IObservable<Int64>` | Timer(`DateTimeOffset` dueTime, `TimeSpan` period, `IScheduler` scheduler) |  | 
| `IObservable<Int64>` | TimerFrame(`Int32` dueTimeFrameCount, `FrameCountType` frameCountType = Update) |  | 
| `IObservable<Int64>` | TimerFrame(`Int32` dueTimeFrameCount, `Int32` periodFrameCount, `FrameCountType` frameCountType = Update) |  | 
| `IObservable<Timestamped<TSource>>` | Timestamp(this `IObservable<TSource>` source) |  | 
| `IObservable<Timestamped<TSource>>` | Timestamp(this `IObservable<TSource>` source, `IScheduler` scheduler) |  | 
| `IObservable<T[]>` | ToArray(this `IObservable<T>` source) |  | 
| `Func<IObservable<T>>` | ToAsync(`Func<T>` function) |  | 
| `Func<IObservable<T>>` | ToAsync(`Func<T>` function, `IScheduler` scheduler) |  | 
| `Func<IObservable<Unit>>` | ToAsync(`Action` action) |  | 
| `Func<IObservable<Unit>>` | ToAsync(`Action` action, `IScheduler` scheduler) |  | 
| `IEnumerator` | ToAwaitableEnumerator(this `IObservable<T>` source, `CancellationToken` cancel = null) |  | 
| `IEnumerator` | ToAwaitableEnumerator(this `IObservable<T>` source, `Action<T>` onResult, `CancellationToken` cancel = null) |  | 
| `IEnumerator` | ToAwaitableEnumerator(this `IObservable<T>` source, `Action<Exception>` onError, `CancellationToken` cancel = null) |  | 
| `IEnumerator` | ToAwaitableEnumerator(this `IObservable<T>` source, `Action<T>` onResult, `Action<Exception>` onError, `CancellationToken` cancel = null) |  | 
| `IObservable<IList<T>>` | ToList(this `IObservable<T>` source) |  | 
| `IObservable<Unit>` | ToObservable(this `IEnumerator` coroutine, `Boolean` publishEveryYield = False) |  | 
| `IObservable<T>` | ToObservable(this `IEnumerable<T>` source) |  | 
| `IObservable<T>` | ToObservable(this `IEnumerable<T>` source, `IScheduler` scheduler) |  | 
| `ObservableYieldInstruction<Unit>` | ToYieldInstruction(this `IEnumerator` coroutine) |  | 
| `ObservableYieldInstruction<Unit>` | ToYieldInstruction(this `IEnumerator` coroutine, `Boolean` throwOnError) |  | 
| `ObservableYieldInstruction<Unit>` | ToYieldInstruction(this `IEnumerator` coroutine, `CancellationToken` cancellationToken) |  | 
| `ObservableYieldInstruction<Unit>` | ToYieldInstruction(this `IEnumerator` coroutine, `Boolean` throwOnError, `CancellationToken` cancellationToken) |  | 
| `ObservableYieldInstruction<T>` | ToYieldInstruction(this `IObservable<T>` source) |  | 
| `ObservableYieldInstruction<T>` | ToYieldInstruction(this `IObservable<T>` source, `CancellationToken` cancel) |  | 
| `ObservableYieldInstruction<T>` | ToYieldInstruction(this `IObservable<T>` source, `Boolean` throwOnError) |  | 
| `ObservableYieldInstruction<T>` | ToYieldInstruction(this `IObservable<T>` source, `Boolean` throwOnError, `CancellationToken` cancel) |  | 
| `T` | Wait(this `IObservable<T>` source) |  | 
| `T` | Wait(this `IObservable<T>` source, `TimeSpan` timeout) |  | 
| `IObservable<T[]>` | WhenAll(`IObservable`1[]` sources) | Specialized for single async operations like Task.WhenAll, Zip.Take(1). | 
| `IObservable<Unit>` | WhenAll(`IObservable`1[]` sources) | Specialized for single async operations like Task.WhenAll, Zip.Take(1). | 
| `IObservable<T[]>` | WhenAll(this `IEnumerable<IObservable<T>>` sources) | Specialized for single async operations like Task.WhenAll, Zip.Take(1). | 
| `IObservable<Unit>` | WhenAll(this `IEnumerable<IObservable<Unit>>` sources) | Specialized for single async operations like Task.WhenAll, Zip.Take(1). | 
| `IObservable<T>` | Where(this `IObservable<T>` source, `Func<T, Boolean>` predicate) |  | 
| `IObservable<T>` | Where(this `IObservable<T>` source, `Func<T, Int32, Boolean>` predicate) |  | 
| `IObservable<TResult>` | WithLatestFrom(this `IObservable<TLeft>` left, `IObservable<TRight>` right, `Func<TLeft, TRight, TResult>` selector) |  | 
| `IObservable<TResult>` | Zip(this `IObservable<TLeft>` left, `IObservable<TRight>` right, `Func<TLeft, TRight, TResult>` selector) |  | 
| `IObservable<IList<T>>` | Zip(this `IEnumerable<IObservable<T>>` sources) |  | 
| `IObservable<IList<T>>` | Zip(`IObservable`1[]` sources) |  | 
| `IObservable<TR>` | Zip(this `IObservable<T1>` source1, `IObservable<T2>` source2, `IObservable<T3>` source3, `ZipFunc<T1, T2, T3, TR>` resultSelector) |  | 
| `IObservable<TR>` | Zip(this `IObservable<T1>` source1, `IObservable<T2>` source2, `IObservable<T3>` source3, `IObservable<T4>` source4, `ZipFunc<T1, T2, T3, T4, TR>` resultSelector) |  | 
| `IObservable<TR>` | Zip(this `IObservable<T1>` source1, `IObservable<T2>` source2, `IObservable<T3>` source3, `IObservable<T4>` source4, `IObservable<T5>` source5, `ZipFunc<T1, T2, T3, T4, T5, TR>` resultSelector) |  | 
| `IObservable<TR>` | Zip(this `IObservable<T1>` source1, `IObservable<T2>` source2, `IObservable<T3>` source3, `IObservable<T4>` source4, `IObservable<T5>` source5, `IObservable<T6>` source6, `ZipFunc<T1, T2, T3, T4, T5, T6, TR>` resultSelector) |  | 
| `IObservable<TR>` | Zip(this `IObservable<T1>` source1, `IObservable<T2>` source2, `IObservable<T3>` source3, `IObservable<T4>` source4, `IObservable<T5>` source5, `IObservable<T6>` source6, `IObservable<T7>` source7, `ZipFunc<T1, T2, T3, T4, T5, T6, T7, TR>` resultSelector) |  | 
| `IObservable<TResult>` | ZipLatest(this `IObservable<TLeft>` left, `IObservable<TRight>` right, `Func<TLeft, TRight, TResult>` selector) |  | 
| `IObservable<IList<T>>` | ZipLatest(this `IEnumerable<IObservable<T>>` sources) |  | 
| `IObservable<IList<TSource>>` | ZipLatest(`IObservable`1[]` sources) |  | 
| `IObservable<TR>` | ZipLatest(this `IObservable<T1>` source1, `IObservable<T2>` source2, `IObservable<T3>` source3, `ZipLatestFunc<T1, T2, T3, TR>` resultSelector) |  | 
| `IObservable<TR>` | ZipLatest(this `IObservable<T1>` source1, `IObservable<T2>` source2, `IObservable<T3>` source3, `IObservable<T4>` source4, `ZipLatestFunc<T1, T2, T3, T4, TR>` resultSelector) |  | 
| `IObservable<TR>` | ZipLatest(this `IObservable<T1>` source1, `IObservable<T2>` source2, `IObservable<T3>` source3, `IObservable<T4>` source4, `IObservable<T5>` source5, `ZipLatestFunc<T1, T2, T3, T4, T5, TR>` resultSelector) |  | 
| `IObservable<TR>` | ZipLatest(this `IObservable<T1>` source1, `IObservable<T2>` source2, `IObservable<T3>` source3, `IObservable<T4>` source4, `IObservable<T5>` source5, `IObservable<T6>` source6, `ZipLatestFunc<T1, T2, T3, T4, T5, T6, TR>` resultSelector) |  | 
| `IObservable<TR>` | ZipLatest(this `IObservable<T1>` source1, `IObservable<T2>` source2, `IObservable<T3>` source3, `IObservable<T4>` source4, `IObservable<T5>` source5, `IObservable<T6>` source6, `IObservable<T7>` source7, `ZipLatestFunc<T1, T2, T3, T4, T5, T6, T7, TR>` resultSelector) |  | 


## `ObservableExtensions`

```csharp
public static class UniRx.ObservableExtensions

```

Static Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `IDisposable` | Subscribe(this `IObservable<T>` source) |  | 
| `IDisposable` | Subscribe(this `IObservable<T>` source, `Action<T>` onNext) |  | 
| `IDisposable` | Subscribe(this `IObservable<T>` source, `Action<T>` onNext, `Action<Exception>` onError) |  | 
| `IDisposable` | Subscribe(this `IObservable<T>` source, `Action<T>` onNext, `Action` onCompleted) |  | 
| `IDisposable` | Subscribe(this `IObservable<T>` source, `Action<T>` onNext, `Action<Exception>` onError, `Action` onCompleted) |  | 
| `IDisposable` | SubscribeWithState(this `IObservable<T>` source, `TState` state, `Action<T, TState>` onNext) |  | 
| `IDisposable` | SubscribeWithState(this `IObservable<T>` source, `TState` state, `Action<T, TState>` onNext, `Action<Exception, TState>` onError) |  | 
| `IDisposable` | SubscribeWithState(this `IObservable<T>` source, `TState` state, `Action<T, TState>` onNext, `Action<TState>` onCompleted) |  | 
| `IDisposable` | SubscribeWithState(this `IObservable<T>` source, `TState` state, `Action<T, TState>` onNext, `Action<Exception, TState>` onError, `Action<TState>` onCompleted) |  | 
| `IDisposable` | SubscribeWithState2(this `IObservable<T>` source, `TState1` state1, `TState2` state2, `Action<T, TState1, TState2>` onNext) |  | 
| `IDisposable` | SubscribeWithState2(this `IObservable<T>` source, `TState1` state1, `TState2` state2, `Action<T, TState1, TState2>` onNext, `Action<Exception, TState1, TState2>` onError) |  | 
| `IDisposable` | SubscribeWithState2(this `IObservable<T>` source, `TState1` state1, `TState2` state2, `Action<T, TState1, TState2>` onNext, `Action<TState1, TState2>` onCompleted) |  | 
| `IDisposable` | SubscribeWithState2(this `IObservable<T>` source, `TState1` state1, `TState2` state2, `Action<T, TState1, TState2>` onNext, `Action<Exception, TState1, TState2>` onError, `Action<TState1, TState2>` onCompleted) |  | 
| `IDisposable` | SubscribeWithState3(this `IObservable<T>` source, `TState1` state1, `TState2` state2, `TState3` state3, `Action<T, TState1, TState2, TState3>` onNext) |  | 
| `IDisposable` | SubscribeWithState3(this `IObservable<T>` source, `TState1` state1, `TState2` state2, `TState3` state3, `Action<T, TState1, TState2, TState3>` onNext, `Action<Exception, TState1, TState2, TState3>` onError) |  | 
| `IDisposable` | SubscribeWithState3(this `IObservable<T>` source, `TState1` state1, `TState2` state2, `TState3` state3, `Action<T, TState1, TState2, TState3>` onNext, `Action<TState1, TState2, TState3>` onCompleted) |  | 
| `IDisposable` | SubscribeWithState3(this `IObservable<T>` source, `TState1` state1, `TState2` state2, `TState3` state3, `Action<T, TState1, TState2, TState3>` onNext, `Action<Exception, TState1, TState2, TState3>` onError, `Action<TState1, TState2, TState3>` onCompleted) |  | 


## `ObservableWWW`

```csharp
public static class UniRx.ObservableWWW

```

Static Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `IObservable<String>` | Get(`String` url, `Dictionary<String, String>` headers = null, `IProgress<Single>` progress = null) |  | 
| `IObservable<Byte[]>` | GetAndGetBytes(`String` url, `Dictionary<String, String>` headers = null, `IProgress<Single>` progress = null) |  | 
| `IObservable<WWW>` | GetWWW(`String` url, `Dictionary<String, String>` headers = null, `IProgress<Single>` progress = null) |  | 
| `IObservable<AssetBundle>` | LoadFromCacheOrDownload(`String` url, `Int32` version, `IProgress<Single>` progress = null) |  | 
| `IObservable<AssetBundle>` | LoadFromCacheOrDownload(`String` url, `Int32` version, `UInt32` crc, `IProgress<Single>` progress = null) |  | 
| `IObservable<AssetBundle>` | LoadFromCacheOrDownload(`String` url, `Hash128` hash128, `IProgress<Single>` progress = null) |  | 
| `IObservable<AssetBundle>` | LoadFromCacheOrDownload(`String` url, `Hash128` hash128, `UInt32` crc, `IProgress<Single>` progress = null) |  | 
| `IObservable<String>` | Post(`String` url, `Byte[]` postData, `IProgress<Single>` progress = null) |  | 
| `IObservable<String>` | Post(`String` url, `Byte[]` postData, `Dictionary<String, String>` headers, `IProgress<Single>` progress = null) |  | 
| `IObservable<String>` | Post(`String` url, `WWWForm` content, `IProgress<Single>` progress = null) |  | 
| `IObservable<String>` | Post(`String` url, `WWWForm` content, `Dictionary<String, String>` headers, `IProgress<Single>` progress = null) |  | 
| `IObservable<Byte[]>` | PostAndGetBytes(`String` url, `Byte[]` postData, `IProgress<Single>` progress = null) |  | 
| `IObservable<Byte[]>` | PostAndGetBytes(`String` url, `Byte[]` postData, `Dictionary<String, String>` headers, `IProgress<Single>` progress = null) |  | 
| `IObservable<Byte[]>` | PostAndGetBytes(`String` url, `WWWForm` content, `IProgress<Single>` progress = null) |  | 
| `IObservable<Byte[]>` | PostAndGetBytes(`String` url, `WWWForm` content, `Dictionary<String, String>` headers, `IProgress<Single>` progress = null) |  | 
| `IObservable<WWW>` | PostWWW(`String` url, `Byte[]` postData, `IProgress<Single>` progress = null) |  | 
| `IObservable<WWW>` | PostWWW(`String` url, `Byte[]` postData, `Dictionary<String, String>` headers, `IProgress<Single>` progress = null) |  | 
| `IObservable<WWW>` | PostWWW(`String` url, `WWWForm` content, `IProgress<Single>` progress = null) |  | 
| `IObservable<WWW>` | PostWWW(`String` url, `WWWForm` content, `Dictionary<String, String>` headers, `IProgress<Single>` progress = null) |  | 


## `ObservableYieldInstruction<T>`

```csharp
public class UniRx.ObservableYieldInstruction<T>
    : IEnumerator<T>, IDisposable, IEnumerator, ICustomYieldInstructionErrorHandler

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Exception` | Error |  | 
| `Boolean` | HasError |  | 
| `Boolean` | HasResult |  | 
| `Boolean` | IsCanceled |  | 
| `Boolean` | IsDone | HasResult || IsCanceled || HasError | 
| `T` | Result |  | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | Dispose() |  | 


## `ObserveExtensions`

```csharp
public static class UniRx.ObserveExtensions

```

Static Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `IObservable<TProperty>` | ObserveEveryValueChanged(this `TSource` source, `Func<TSource, TProperty>` propertySelector, `FrameCountType` frameCountType = Update) |  | 
| `IObservable<TProperty>` | ObserveEveryValueChanged(this `TSource` source, `Func<TSource, TProperty>` propertySelector, `FrameCountType` frameCountType, `IEqualityComparer<TProperty>` comparer) |  | 


## `Observer`

```csharp
public static class UniRx.Observer

```

Static Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `IObserver<T>` | Create(`Action<T>` onNext) |  | 
| `IObserver<T>` | Create(`Action<T>` onNext, `Action<Exception>` onError) |  | 
| `IObserver<T>` | Create(`Action<T>` onNext, `Action` onCompleted) |  | 
| `IObserver<T>` | Create(`Action<T>` onNext, `Action<Exception>` onError, `Action` onCompleted) |  | 
| `IObserver<T>` | CreateAutoDetachObserver(`IObserver<T>` observer, `IDisposable` disposable) |  | 
| `IObserver<T>` | CreateSubscribeObserver(`Action<T>` onNext, `Action<Exception>` onError, `Action` onCompleted) |  | 
| `IObserver<T>` | CreateSubscribeWithState2Observer(`TState1` state1, `TState2` state2, `Action<T, TState1, TState2>` onNext, `Action<Exception, TState1, TState2>` onError, `Action<TState1, TState2>` onCompleted) |  | 
| `IObserver<T>` | CreateSubscribeWithState3Observer(`TState1` state1, `TState2` state2, `TState3` state3, `Action<T, TState1, TState2, TState3>` onNext, `Action<Exception, TState1, TState2, TState3>` onError, `Action<TState1, TState2, TState3>` onCompleted) |  | 
| `IObserver<T>` | CreateSubscribeWithStateObserver(`TState` state, `Action<T, TState>` onNext, `Action<Exception, TState>` onError, `Action<TState>` onCompleted) |  | 


## `ObserverExtensions`

```csharp
public static class UniRx.ObserverExtensions

```

Static Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `IObserver<T>` | Synchronize(this `IObserver<T>` observer) |  | 
| `IObserver<T>` | Synchronize(this `IObserver<T>` observer, `Object` gate) |  | 


## `OptimizedObservableExtensions`

```csharp
public static class UniRx.OptimizedObservableExtensions

```

Static Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Boolean` | IsRequiredSubscribeOnCurrentThread(this `IObservable<T>` source) |  | 
| `Boolean` | IsRequiredSubscribeOnCurrentThread(this `IObservable<T>` source, `IScheduler` scheduler) |  | 


## `Pair<T>`

```csharp
public struct UniRx.Pair<T>
    : IEquatable<Pair<T>>

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `T` | Current |  | 
| `T` | Previous |  | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Boolean` | Equals(`Object` obj) |  | 
| `Boolean` | Equals(`Pair<T>` other) |  | 
| `Int32` | GetHashCode() |  | 
| `String` | ToString() |  | 


## `PresenterBase`

[Obsolete]PresenterBase can control dependency of presenter's hierarchy.
```csharp
public abstract class UniRx.PresenterBase
    : PresenterBase<Unit>, IPresenter

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | BeforeInitialize(`Unit` argument) | Same as Start but called before children initialized, it's chance for propagate argument to children. | 
| `void` | BeforeInitialize() | Same as Start but called before children initialized, it's chance for propagate argument to children. | 
| `void` | ForceInitialize() | Force Start BeforeInitialize/Initialize. If you create presenter dynamically, maybe useful. | 
| `void` | Initialize(`Unit` argument) | Same as Start but called after all children are initialized. | 
| `void` | Initialize() | Same as Start but called after all children are initialized. | 


## `PresenterBase<T>`

[Obsolete]PresenterBase can control dependency of presenter's hierarchy.
```csharp
public abstract class UniRx.PresenterBase<T>
    : MonoBehaviour, IPresenter

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `IPresenter[]` | Children | Dependency on hierarchy of this presenter. If Children is empty, you can return this.EmptyChildren. | 
| `IPresenter` | Parent |  | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | Awake() | Infrastructure method called by UnityEngine. If you needs override Awake, override OnAwake. | 
| `void` | BeforeInitialize(`T` argument) | Same as Start but called before children initialized, it's chance for propagate argument to children. | 
| `void` | ForceInitialize(`T` argument) | Force Start BeforeInitialize/Initialize. If you create presenter dynamically, maybe useful. | 
| `void` | Initialize(`T` argument) | Same as Start but called after all children are initialized. | 
| `IObservable<Unit>` | InitializeAsObservable() | Observable sequence called after initialize completed. | 
| `void` | OnAwake() | An alternative of Awake. | 
| `void` | PropagateArgument(`T` argument) | Propagate(Set) argument. | 
| `void` | Start() | Infrastructure method called by UnityEngine. don't call directly, don't override, don't hide! | 


Static Fields

| Type | Name | Summary | 
| --- | --- | --- | 
| `IPresenter[]` | EmptyChildren |  | 


## `Progress<T>`

```csharp
public class UniRx.Progress<T>
    : IProgress<T>

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | Report(`T` value) |  | 


## `QuaternionReactiveProperty`

Inspectable ReactiveProperty.
```csharp
public class UniRx.QuaternionReactiveProperty
    : ReactiveProperty<Quaternion>, IReactiveProperty<Quaternion>, IReadOnlyReactiveProperty<Quaternion>, IObservable<Quaternion>, IDisposable, IOptimizedObservable<Quaternion>

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `IEqualityComparer<Quaternion>` | EqualityComparer |  | 


## `RangeReactivePropertyAttribute`

Enables range input field for Int/FloatReactiveProperty.
```csharp
public class UniRx.RangeReactivePropertyAttribute
    : PropertyAttribute, _Attribute

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Single` | Max |  | 
| `Single` | Min |  | 


## `ReactiveCollection<T>`

```csharp
public class UniRx.ReactiveCollection<T>
    : Collection<T>, IList<T>, ICollection<T>, IEnumerable<T>, IEnumerable, IList, ICollection, IReadOnlyList<T>, IReadOnlyCollection<T>, IReactiveCollection<T>, IReadOnlyReactiveCollection<T>, IDisposable

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | ClearItems() |  | 
| `void` | Dispose(`Boolean` disposing) |  | 
| `void` | Dispose() |  | 
| `void` | InsertItem(`Int32` index, `T` item) |  | 
| `void` | Move(`Int32` oldIndex, `Int32` newIndex) |  | 
| `void` | MoveItem(`Int32` oldIndex, `Int32` newIndex) |  | 
| `IObservable<CollectionAddEvent<T>>` | ObserveAdd() |  | 
| `IObservable<Int32>` | ObserveCountChanged(`Boolean` notifyCurrentCount = False) |  | 
| `IObservable<CollectionMoveEvent<T>>` | ObserveMove() |  | 
| `IObservable<CollectionRemoveEvent<T>>` | ObserveRemove() |  | 
| `IObservable<CollectionReplaceEvent<T>>` | ObserveReplace() |  | 
| `IObservable<Unit>` | ObserveReset() |  | 
| `void` | RemoveItem(`Int32` index) |  | 
| `void` | SetItem(`Int32` index, `T` item) |  | 


## `ReactiveCollectionExtensions`

```csharp
public static class UniRx.ReactiveCollectionExtensions

```

Static Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `ReactiveCollection<T>` | ToReactiveCollection(this `IEnumerable<T>` source) |  | 


## `ReactiveCommand`

Represents ReactiveCommand<Unit>
```csharp
public class UniRx.ReactiveCommand
    : ReactiveCommand<Unit>, IReactiveCommand<Unit>, IObservable<Unit>, IDisposable

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Boolean` | Execute() | Push null to subscribers. | 
| `void` | ForceExecute() | Force push parameter to subscribers. | 


## `ReactiveCommand<T>`

```csharp
public class UniRx.ReactiveCommand<T>
    : IReactiveCommand<T>, IObservable<T>, IDisposable

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `IReadOnlyReactiveProperty<Boolean>` | CanExecute |  | 
| `Boolean` | IsDisposed |  | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | Dispose() | Stop all subscription and lock CanExecute is false. | 
| `Boolean` | Execute(`T` parameter) | Push parameter to subscribers when CanExecute. | 
| `void` | ForceExecute(`T` parameter) | Force push parameter to subscribers. | 
| `IDisposable` | Subscribe(`IObserver<T>` observer) | Subscribe execute. | 


## `ReactiveCommandExtensions`

```csharp
public static class UniRx.ReactiveCommandExtensions

```

Static Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `IDisposable` | BindTo(this `ReactiveCommand<Unit>` command, `Button` button) | Bind RaectiveCommand to button's interactable and onClick. | 
| `IDisposable` | BindToButtonOnClick(this `IObservable<Boolean>` canExecuteSource, `Button` button, `Action<Unit>` onClick, `Boolean` initialValue = True) | Bind canExecuteSource to button's interactable and onClick and register onClick action to command. | 
| `IDisposable` | BindToOnClick(this `ReactiveCommand<Unit>` command, `Button` button, `Action<Unit>` onClick) | Bind RaectiveCommand to button's interactable and onClick and register onClick action to command. | 
| `ReactiveCommand` | ToReactiveCommand(this `IObservable<Boolean>` canExecuteSource, `Boolean` initialValue = True) | Create non parameter commands. CanExecute is changed from canExecute sequence. | 
| `ReactiveCommand<T>` | ToReactiveCommand(this `IObservable<Boolean>` canExecuteSource, `Boolean` initialValue = True) | Create non parameter commands. CanExecute is changed from canExecute sequence. | 


## `ReactiveDictionary<TKey, TValue>`

```csharp
public class UniRx.ReactiveDictionary<TKey, TValue>
    : IReactiveDictionary<TKey, TValue>, IReadOnlyReactiveDictionary<TKey, TValue>, IEnumerable<KeyValuePair<TKey, TValue>>, IEnumerable, IDictionary<TKey, TValue>, ICollection<KeyValuePair<TKey, TValue>>, IDictionary, ICollection, IDisposable, ISerializable, IDeserializationCallback

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Int32` | Count |  | 
| `TValue` | Item |  | 
| `KeyCollection<TKey, TValue>` | Keys |  | 
| `ValueCollection<TKey, TValue>` | Values |  | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | Add(`TKey` key, `TValue` value) |  | 
| `void` | Clear() |  | 
| `Boolean` | ContainsKey(`TKey` key) |  | 
| `void` | Dispose(`Boolean` disposing) |  | 
| `void` | Dispose() |  | 
| `Enumerator<TKey, TValue>` | GetEnumerator() |  | 
| `void` | GetObjectData(`SerializationInfo` info, `StreamingContext` context) |  | 
| `IObservable<DictionaryAddEvent<TKey, TValue>>` | ObserveAdd() |  | 
| `IObservable<Int32>` | ObserveCountChanged() |  | 
| `IObservable<DictionaryRemoveEvent<TKey, TValue>>` | ObserveRemove() |  | 
| `IObservable<DictionaryReplaceEvent<TKey, TValue>>` | ObserveReplace() |  | 
| `IObservable<Unit>` | ObserveReset() |  | 
| `void` | OnDeserialization(`Object` sender) |  | 
| `Boolean` | Remove(`TKey` key) |  | 
| `Boolean` | TryGetValue(`TKey` key, `TValue&` value) |  | 


## `ReactiveDictionaryExtensions`

```csharp
public static class UniRx.ReactiveDictionaryExtensions

```

Static Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `ReactiveDictionary<TKey, TValue>` | ToReactiveDictionary(this `Dictionary<TKey, TValue>` dictionary) |  | 


## `ReactiveProperty<T>`

Lightweight property broker.
```csharp
public class UniRx.ReactiveProperty<T>
    : IReactiveProperty<T>, IReadOnlyReactiveProperty<T>, IObservable<T>, IDisposable, IOptimizedObservable<T>

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `IEqualityComparer<T>` | EqualityComparer |  | 
| `Boolean` | HasValue |  | 
| `T` | Value |  | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | Dispose() |  | 
| `void` | Dispose(`Boolean` disposing) |  | 
| `Boolean` | IsRequiredSubscribeOnCurrentThread() |  | 
| `void` | SetValue(`T` value) |  | 
| `void` | SetValueAndForceNotify(`T` value) |  | 
| `IDisposable` | Subscribe(`IObserver<T>` observer) |  | 
| `String` | ToString() |  | 


## `ReactivePropertyExtensions`

Extension methods of ReactiveProperty<T>
```csharp
public static class UniRx.ReactivePropertyExtensions

```

Static Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `IObservable<Boolean>` | CombineLatestValuesAreAllFalse(this `IEnumerable<IObservable<Boolean>>` sources) | Lastest values of each sequence are all false. | 
| `IObservable<Boolean>` | CombineLatestValuesAreAllTrue(this `IEnumerable<IObservable<Boolean>>` sources) | Lastest values of each sequence are all true. | 
| `IObservable<T>` | SkipLatestValueOnSubscribe(this `IReadOnlyReactiveProperty<T>` source) |  | 
| `ReactiveProperty<T>` | ToReactiveProperty(this `IObservable<T>` source) |  | 
| `ReactiveProperty<T>` | ToReactiveProperty(this `IObservable<T>` source, `T` initialValue) |  | 
| `ReadOnlyReactiveProperty<T>` | ToReadOnlyReactiveProperty(this `IObservable<T>` source) |  | 
| `ReadOnlyReactiveProperty<T>` | ToReadOnlyReactiveProperty(this `IObservable<T>` source, `T` initialValue) |  | 
| `ReadOnlyReactiveProperty<T>` | ToSequentialReadOnlyReactiveProperty(this `IObservable<T>` source) |  | 
| `ReadOnlyReactiveProperty<T>` | ToSequentialReadOnlyReactiveProperty(this `IObservable<T>` source, `T` initialValue) |  | 


## `ReadOnlyReactiveProperty<T>`

Lightweight property broker.
```csharp
public class UniRx.ReadOnlyReactiveProperty<T>
    : IReadOnlyReactiveProperty<T>, IObservable<T>, IDisposable, IOptimizedObservable<T>

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `IEqualityComparer<T>` | EqualityComparer |  | 
| `Boolean` | HasValue |  | 
| `T` | Value |  | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | Dispose() |  | 
| `void` | Dispose(`Boolean` disposing) |  | 
| `Boolean` | IsRequiredSubscribeOnCurrentThread() |  | 
| `IDisposable` | Subscribe(`IObserver<T>` observer) |  | 
| `String` | ToString() |  | 


## `RectReactiveProperty`

Inspectable ReactiveProperty.
```csharp
public class UniRx.RectReactiveProperty
    : ReactiveProperty<Rect>, IReactiveProperty<Rect>, IReadOnlyReactiveProperty<Rect>, IObservable<Rect>, IDisposable, IOptimizedObservable<Rect>

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `IEqualityComparer<Rect>` | EqualityComparer |  | 


## `RefCountDisposable`

Represents a disposable resource that only disposes its underlying disposable resource when all dependent disposable objects have been disposed.
```csharp
public class UniRx.RefCountDisposable
    : ICancelable, IDisposable

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Boolean` | IsDisposed | Gets a value that indicates whether the object is disposed. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | Dispose() | Disposes the underlying disposable only when all dependent disposables have been disposed. | 
| `IDisposable` | GetDisposable() | Returns a dependent disposable that when disposed decreases the refcount on the underlying disposable. | 


## `ReplaySubject<T>`

```csharp
public class UniRx.ReplaySubject<T>
    : ISubject<T>, ISubject<T, T>, IObserver<T>, IObservable<T>, IOptimizedObservable<T>, IDisposable

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | Dispose() |  | 
| `Boolean` | IsRequiredSubscribeOnCurrentThread() |  | 
| `void` | OnCompleted() |  | 
| `void` | OnError(`Exception` error) |  | 
| `void` | OnNext(`T` value) |  | 
| `IDisposable` | Subscribe(`IObserver<T>` observer) |  | 


## `ScenePlaybackDetector`

```csharp
public class UniRx.ScenePlaybackDetector

```

Static Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Boolean` | IsPlaying |  | 


Static Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | OnDidReloadScripts() |  | 


## `ScheduledDisposable`

```csharp
public class UniRx.ScheduledDisposable
    : ICancelable, IDisposable

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `IDisposable` | Disposable |  | 
| `Boolean` | IsDisposed |  | 
| `IScheduler` | Scheduler |  | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | Dispose() |  | 


## `ScheduledNotifier<T>`

Notify value on setuped scheduler.
```csharp
public class UniRx.ScheduledNotifier<T>
    : IObservable<T>, IProgress<T>

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | Report(`T` value) | Push value to subscribers on setuped scheduler. | 
| `IDisposable` | Report(`T` value, `TimeSpan` dueTime) | Push value to subscribers on setuped scheduler. | 
| `IDisposable` | Report(`T` value, `DateTimeOffset` dueTime) | Push value to subscribers on setuped scheduler. | 
| `IDisposable` | Subscribe(`IObserver<T>` observer) | Subscribe observer. | 


## `Scheduler`

```csharp
public static class UniRx.Scheduler

```

Static Fields

| Type | Name | Summary | 
| --- | --- | --- | 
| `IScheduler` | CurrentThread |  | 
| `IScheduler` | Immediate |  | 
| `IScheduler` | ThreadPool |  | 


Static Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Boolean` | IsCurrentThreadSchedulerScheduleRequired |  | 
| `IScheduler` | MainThread | Unity native MainThread Queue Scheduler. Run on mainthread and delayed on coroutine update loop, elapsed time is calculated based on Time.time. | 
| `IScheduler` | MainThreadEndOfFrame | Run on end of frame mainthread, delay elapsed time is calculated based on Time.deltaTime. | 
| `IScheduler` | MainThreadFixedUpdate | Run on fixed update mainthread, delay elapsed time is calculated based on Time.fixedTime. | 
| `IScheduler` | MainThreadIgnoreTimeScale | Another MainThread scheduler, delay elapsed time is calculated based on Time.unscaledDeltaTime. | 
| `DateTimeOffset` | Now |  | 


Static Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `TimeSpan` | Normalize(`TimeSpan` timeSpan) |  | 
| `IDisposable` | Schedule(this `IScheduler` scheduler, `DateTimeOffset` dueTime, `Action` action) |  | 
| `IDisposable` | Schedule(this `IScheduler` scheduler, `Action<Action>` action) |  | 
| `IDisposable` | Schedule(this `IScheduler` scheduler, `TimeSpan` dueTime, `Action<Action<TimeSpan>>` action) |  | 
| `IDisposable` | Schedule(this `IScheduler` scheduler, `DateTimeOffset` dueTime, `Action<Action<DateTimeOffset>>` action) |  | 
| `void` | SetDefaultForUnity() |  | 


## `SerialDisposable`

```csharp
public class UniRx.SerialDisposable
    : IDisposable, ICancelable

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `IDisposable` | Disposable |  | 
| `Boolean` | IsDisposed |  | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | Dispose() |  | 


## `SingleAssignmentDisposable`

```csharp
public class UniRx.SingleAssignmentDisposable
    : IDisposable, ICancelable

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `IDisposable` | Disposable |  | 
| `Boolean` | IsDisposed |  | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | Dispose() |  | 


## `StableCompositeDisposable`

Represents a group of disposable resources that are disposed together.
```csharp
public abstract class UniRx.StableCompositeDisposable
    : ICancelable, IDisposable

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Boolean` | IsDisposed | Gets a value that indicates whether the object is disposed. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | Dispose() | Disposes all disposables in the group. | 


Static Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `ICancelable` | Create(`IDisposable` disposable1, `IDisposable` disposable2) | Creates a new group containing two disposable resources that are disposed together. | 
| `ICancelable` | Create(`IDisposable` disposable1, `IDisposable` disposable2, `IDisposable` disposable3) | Creates a new group containing two disposable resources that are disposed together. | 
| `ICancelable` | Create(`IDisposable` disposable1, `IDisposable` disposable2, `IDisposable` disposable3, `IDisposable` disposable4) | Creates a new group containing two disposable resources that are disposed together. | 
| `ICancelable` | Create(`IDisposable[]` disposables) | Creates a new group containing two disposable resources that are disposed together. | 
| `ICancelable` | Create(`IEnumerable<IDisposable>` disposables) | Creates a new group containing two disposable resources that are disposed together. | 
| `ICancelable` | CreateUnsafe(`IDisposable[]` disposables) | Creates a new group of disposable resources that are disposed together. Array is not copied, it's unsafe but optimized. | 


## `StringReactiveProperty`

Inspectable ReactiveProperty.
```csharp
public class UniRx.StringReactiveProperty
    : ReactiveProperty<String>, IReactiveProperty<String>, IReadOnlyReactiveProperty<String>, IObservable<String>, IDisposable, IOptimizedObservable<String>

```

## `Subject<T>`

```csharp
public class UniRx.Subject<T>
    : ISubject<T>, ISubject<T, T>, IObserver<T>, IObservable<T>, IDisposable, IOptimizedObservable<T>

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Boolean` | HasObservers |  | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | Dispose() |  | 
| `Boolean` | IsRequiredSubscribeOnCurrentThread() |  | 
| `void` | OnCompleted() |  | 
| `void` | OnError(`Exception` error) |  | 
| `void` | OnNext(`T` value) |  | 
| `IDisposable` | Subscribe(`IObserver<T>` observer) |  | 


## `SubjectExtensions`

```csharp
public static class UniRx.SubjectExtensions

```

Static Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `ISubject<T>` | Synchronize(this `ISubject<T>` subject) |  | 
| `ISubject<T>` | Synchronize(this `ISubject<T>` subject, `Object` gate) |  | 


## `TimeInterval<T>`

Represents a value associated with time interval information.  The time interval can represent the time it took to produce the value, the interval relative to a previous value, the value's delivery time relative to a base, etc.
```csharp
public struct UniRx.TimeInterval<T>
    : IEquatable<TimeInterval<T>>

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `TimeSpan` | Interval | Gets the interval. | 
| `T` | Value | Gets the value. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Boolean` | Equals(`TimeInterval<T>` other) | Determines whether the current TimeInterval<T> value has the same Value and Interval as a specified TimeInterval<T> value. | 
| `Boolean` | Equals(`Object` obj) | Determines whether the current TimeInterval<T> value has the same Value and Interval as a specified TimeInterval<T> value. | 
| `Int32` | GetHashCode() | Returns the hash code for the current TimeInterval<T> value. | 
| `String` | ToString() | Returns a string representation of the current TimeInterval<T> value. | 


## `Timestamped`

A helper class with a factory method for creating Timestamped<T> instances.
```csharp
public static class UniRx.Timestamped

```

Static Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Timestamped<T>` | Create(`T` value, `DateTimeOffset` timestamp) |  | 


## `Timestamped<T>`

Represents value with a timestamp on it.  The timestamp typically represents the time the value was received, using an IScheduler's clock to obtain the current time.
```csharp
public struct UniRx.Timestamped<T>
    : IEquatable<Timestamped<T>>

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `DateTimeOffset` | Timestamp | Gets the timestamp. | 
| `T` | Value | Gets the value. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Boolean` | Equals(`Timestamped<T>` other) | Determines whether the current Timestamped<T> value has the same Value and Timestamp as a specified Timestamped<T> value. | 
| `Boolean` | Equals(`Object` obj) | Determines whether the current Timestamped<T> value has the same Value and Timestamp as a specified Timestamped<T> value. | 
| `Int32` | GetHashCode() | Returns the hash code for the current Timestamped<T> value. | 
| `String` | ToString() | Returns a string representation of the current Timestamped<T> value. | 


## `Tuple`

```csharp
public static class UniRx.Tuple

```

Static Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Tuple<T1, T2, T3, T4, T5, T6, T7, Tuple<T8>>` | Create(`T1` item1, `T2` item2, `T3` item3, `T4` item4, `T5` item5, `T6` item6, `T7` item7, `T8` item8) |  | 
| `Tuple<T1, T2, T3, T4, T5, T6, T7>` | Create(`T1` item1, `T2` item2, `T3` item3, `T4` item4, `T5` item5, `T6` item6, `T7` item7) |  | 
| `Tuple<T1, T2, T3, T4, T5, T6>` | Create(`T1` item1, `T2` item2, `T3` item3, `T4` item4, `T5` item5, `T6` item6) |  | 
| `Tuple<T1, T2, T3, T4, T5>` | Create(`T1` item1, `T2` item2, `T3` item3, `T4` item4, `T5` item5) |  | 
| `Tuple<T1, T2, T3, T4>` | Create(`T1` item1, `T2` item2, `T3` item3, `T4` item4) |  | 
| `Tuple<T1, T2, T3>` | Create(`T1` item1, `T2` item2, `T3` item3) |  | 
| `Tuple<T1, T2>` | Create(`T1` item1, `T2` item2) |  | 
| `Tuple<T1>` | Create(`T1` item1) |  | 


## `Tuple<T1>`

```csharp
public struct UniRx.Tuple<T1>
    : IStructuralEquatable, IStructuralComparable, IComparable, ITuple, IEquatable<Tuple<T1>>

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `T1` | Item1 |  | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Boolean` | Equals(`Object` obj) |  | 
| `Boolean` | Equals(`Tuple<T1>` other) |  | 
| `Int32` | GetHashCode() |  | 
| `String` | ToString() |  | 


## `Tuple<T1, T2>`

```csharp
public struct UniRx.Tuple<T1, T2>
    : IStructuralEquatable, IStructuralComparable, IComparable, ITuple, IEquatable<Tuple<T1, T2>>

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `T1` | Item1 |  | 
| `T2` | Item2 |  | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Boolean` | Equals(`Object` obj) |  | 
| `Boolean` | Equals(`Tuple<T1, T2>` other) |  | 
| `Int32` | GetHashCode() |  | 
| `String` | ToString() |  | 


## `Tuple<T1, T2, T3>`

```csharp
public struct UniRx.Tuple<T1, T2, T3>
    : IStructuralEquatable, IStructuralComparable, IComparable, ITuple, IEquatable<Tuple<T1, T2, T3>>

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `T1` | Item1 |  | 
| `T2` | Item2 |  | 
| `T3` | Item3 |  | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Boolean` | Equals(`Object` obj) |  | 
| `Boolean` | Equals(`Tuple<T1, T2, T3>` other) |  | 
| `Int32` | GetHashCode() |  | 
| `String` | ToString() |  | 


## `Tuple<T1, T2, T3, T4>`

```csharp
public struct UniRx.Tuple<T1, T2, T3, T4>
    : IStructuralEquatable, IStructuralComparable, IComparable, ITuple, IEquatable<Tuple<T1, T2, T3, T4>>

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `T1` | Item1 |  | 
| `T2` | Item2 |  | 
| `T3` | Item3 |  | 
| `T4` | Item4 |  | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Boolean` | Equals(`Object` obj) |  | 
| `Boolean` | Equals(`Tuple<T1, T2, T3, T4>` other) |  | 
| `Int32` | GetHashCode() |  | 
| `String` | ToString() |  | 


## `Tuple<T1, T2, T3, T4, T5>`

```csharp
public struct UniRx.Tuple<T1, T2, T3, T4, T5>
    : IStructuralEquatable, IStructuralComparable, IComparable, ITuple, IEquatable<Tuple<T1, T2, T3, T4, T5>>

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `T1` | Item1 |  | 
| `T2` | Item2 |  | 
| `T3` | Item3 |  | 
| `T4` | Item4 |  | 
| `T5` | Item5 |  | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Boolean` | Equals(`Object` obj) |  | 
| `Boolean` | Equals(`Tuple<T1, T2, T3, T4, T5>` other) |  | 
| `Int32` | GetHashCode() |  | 
| `String` | ToString() |  | 


## `Tuple<T1, T2, T3, T4, T5, T6>`

```csharp
public struct UniRx.Tuple<T1, T2, T3, T4, T5, T6>
    : IStructuralEquatable, IStructuralComparable, IComparable, ITuple, IEquatable<Tuple<T1, T2, T3, T4, T5, T6>>

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `T1` | Item1 |  | 
| `T2` | Item2 |  | 
| `T3` | Item3 |  | 
| `T4` | Item4 |  | 
| `T5` | Item5 |  | 
| `T6` | Item6 |  | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Boolean` | Equals(`Object` obj) |  | 
| `Boolean` | Equals(`Tuple<T1, T2, T3, T4, T5, T6>` other) |  | 
| `Int32` | GetHashCode() |  | 
| `String` | ToString() |  | 


## `Tuple<T1, T2, T3, T4, T5, T6, T7>`

```csharp
public struct UniRx.Tuple<T1, T2, T3, T4, T5, T6, T7>
    : IStructuralEquatable, IStructuralComparable, IComparable, ITuple, IEquatable<Tuple<T1, T2, T3, T4, T5, T6, T7>>

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `T1` | Item1 |  | 
| `T2` | Item2 |  | 
| `T3` | Item3 |  | 
| `T4` | Item4 |  | 
| `T5` | Item5 |  | 
| `T6` | Item6 |  | 
| `T7` | Item7 |  | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Boolean` | Equals(`Object` obj) |  | 
| `Boolean` | Equals(`Tuple<T1, T2, T3, T4, T5, T6, T7>` other) |  | 
| `Int32` | GetHashCode() |  | 
| `String` | ToString() |  | 


## `Tuple<T1, T2, T3, T4, T5, T6, T7, TRest>`

```csharp
public class UniRx.Tuple<T1, T2, T3, T4, T5, T6, T7, TRest>
    : IStructuralEquatable, IStructuralComparable, IComparable, ITuple, IEquatable<Tuple<T1, T2, T3, T4, T5, T6, T7, TRest>>

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `T1` | Item1 |  | 
| `T2` | Item2 |  | 
| `T3` | Item3 |  | 
| `T4` | Item4 |  | 
| `T5` | Item5 |  | 
| `T6` | Item6 |  | 
| `T7` | Item7 |  | 
| `TRest` | Rest |  | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Boolean` | Equals(`Object` obj) |  | 
| `Boolean` | Equals(`Tuple<T1, T2, T3, T4, T5, T6, T7, TRest>` other) |  | 
| `Int32` | GetHashCode() |  | 
| `String` | ToString() |  | 


## `Unit`

```csharp
public struct UniRx.Unit
    : IEquatable<Unit>

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Boolean` | Equals(`Unit` other) |  | 
| `Boolean` | Equals(`Object` obj) |  | 
| `Int32` | GetHashCode() |  | 
| `String` | ToString() |  | 


Static Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Unit` | Default |  | 


## `UnityEqualityComparer`

```csharp
public static class UniRx.UnityEqualityComparer

```

Static Fields

| Type | Name | Summary | 
| --- | --- | --- | 
| `IEqualityComparer<Bounds>` | Bounds |  | 
| `IEqualityComparer<Color>` | Color |  | 
| `IEqualityComparer<Quaternion>` | Quaternion |  | 
| `IEqualityComparer<Rect>` | Rect |  | 
| `IEqualityComparer<Vector2>` | Vector2 |  | 
| `IEqualityComparer<Vector3>` | Vector3 |  | 
| `IEqualityComparer<Vector4>` | Vector4 |  | 


Static Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `IEqualityComparer<T>` | GetDefault() |  | 


## `UnityEventExtensions`

```csharp
public static class UniRx.UnityEventExtensions

```

Static Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `IObservable<Unit>` | AsObservable(this `UnityEvent` unityEvent) |  | 
| `IObservable<T>` | AsObservable(this `UnityEvent<T>` unityEvent) |  | 
| `IObservable<Tuple<T0, T1>>` | AsObservable(this `UnityEvent<T0, T1>` unityEvent) |  | 
| `IObservable<Tuple<T0, T1, T2>>` | AsObservable(this `UnityEvent<T0, T1, T2>` unityEvent) |  | 
| `IObservable<Tuple<T0, T1, T2, T3>>` | AsObservable(this `UnityEvent<T0, T1, T2, T3>` unityEvent) |  | 


## `UnityGraphicExtensions`

```csharp
public static class UniRx.UnityGraphicExtensions

```

Static Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `IObservable<Unit>` | DirtyLayoutCallbackAsObservable(this `Graphic` graphic) |  | 
| `IObservable<Unit>` | DirtyMaterialCallbackAsObservable(this `Graphic` graphic) |  | 
| `IObservable<Unit>` | DirtyVerticesCallbackAsObservable(this `Graphic` graphic) |  | 


## `UnityUIComponentExtensions`

```csharp
public static class UniRx.UnityUIComponentExtensions

```

Static Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `IObservable<Unit>` | OnClickAsObservable(this `Button` button) | Observe onClick event. | 
| `IObservable<String>` | OnEndEditAsObservable(this `InputField` inputField) | Observe onEndEdit(Submit) event. | 
| `IObservable<Boolean>` | OnValueChangedAsObservable(this `Toggle` toggle) | Observe onValueChanged with current `isOn` value on subscribe. | 
| `IObservable<Single>` | OnValueChangedAsObservable(this `Scrollbar` scrollbar) | Observe onValueChanged with current `isOn` value on subscribe. | 
| `IObservable<Vector2>` | OnValueChangedAsObservable(this `ScrollRect` scrollRect) | Observe onValueChanged with current `isOn` value on subscribe. | 
| `IObservable<Single>` | OnValueChangedAsObservable(this `Slider` slider) | Observe onValueChanged with current `isOn` value on subscribe. | 
| `IObservable<String>` | OnValueChangedAsObservable(this `InputField` inputField) | Observe onValueChanged with current `isOn` value on subscribe. | 
| `IDisposable` | SubscribeToInteractable(this `IObservable<Boolean>` source, `Selectable` selectable) |  | 
| `IDisposable` | SubscribeToText(this `IObservable<String>` source, `Text` text) |  | 
| `IDisposable` | SubscribeToText(this `IObservable<T>` source, `Text` text) |  | 
| `IDisposable` | SubscribeToText(this `IObservable<T>` source, `Text` text, `Func<T, String>` selector) |  | 


## `Vector2ReactiveProperty`

Inspectable ReactiveProperty.
```csharp
public class UniRx.Vector2ReactiveProperty
    : ReactiveProperty<Vector2>, IReactiveProperty<Vector2>, IReadOnlyReactiveProperty<Vector2>, IObservable<Vector2>, IDisposable, IOptimizedObservable<Vector2>

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `IEqualityComparer<Vector2>` | EqualityComparer |  | 


## `Vector3ReactiveProperty`

Inspectable ReactiveProperty.
```csharp
public class UniRx.Vector3ReactiveProperty
    : ReactiveProperty<Vector3>, IReactiveProperty<Vector3>, IReadOnlyReactiveProperty<Vector3>, IObservable<Vector3>, IDisposable, IOptimizedObservable<Vector3>

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `IEqualityComparer<Vector3>` | EqualityComparer |  | 


## `Vector4ReactiveProperty`

Inspectable ReactiveProperty.
```csharp
public class UniRx.Vector4ReactiveProperty
    : ReactiveProperty<Vector4>, IReactiveProperty<Vector4>, IReadOnlyReactiveProperty<Vector4>, IObservable<Vector4>, IDisposable, IOptimizedObservable<Vector4>

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `IEqualityComparer<Vector4>` | EqualityComparer |  | 


## `WebRequestExtensions`

```csharp
public static class UniRx.WebRequestExtensions

```

Static Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `IObservable<Stream>` | GetRequestStreamAsObservable(this `WebRequest` request) |  | 
| `IObservable<WebResponse>` | GetResponseAsObservable(this `WebRequest` request) |  | 
| `IObservable<HttpWebResponse>` | GetResponseAsObservable(this `HttpWebRequest` request) |  | 


## `WWWErrorException`

```csharp
public class UniRx.WWWErrorException
    : Exception, ISerializable, _Exception

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Boolean` | HasResponse |  | 
| `String` | RawErrorMessage |  | 
| `Dictionary<String, String>` | ResponseHeaders |  | 
| `HttpStatusCode` | StatusCode |  | 
| `String` | Text |  | 
| `WWW` | WWW |  | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | ToString() |  | 


