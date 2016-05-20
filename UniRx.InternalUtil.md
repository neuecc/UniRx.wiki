## `DisposedObserver<T>`

```csharp
public class UniRx.InternalUtil.DisposedObserver<T>
    : IObserver<T>

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | OnCompleted() |  | 
| `void` | OnError(`Exception` error) |  | 
| `void` | OnNext(`T` value) |  | 


## `EmptyObserver<T>`

```csharp
public class UniRx.InternalUtil.EmptyObserver<T>
    : IObserver<T>

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | OnCompleted() |  | 
| `void` | OnError(`Exception` error) |  | 
| `void` | OnNext(`T` value) |  | 


## `ImmutableList<T>`

```csharp
public class UniRx.InternalUtil.ImmutableList<T>

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `T[]` | Data |  | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `ImmutableList<T>` | Add(`T` value) |  | 
| `Int32` | IndexOf(`T` value) |  | 
| `ImmutableList<T>` | Remove(`T` value) |  | 


## `ListObserver<T>`

```csharp
public class UniRx.InternalUtil.ListObserver<T>
    : IObserver<T>

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `IObserver<T>` | Add(`IObserver<T>` observer) |  | 
| `void` | OnCompleted() |  | 
| `void` | OnError(`Exception` error) |  | 
| `void` | OnNext(`T` value) |  | 
| `IObserver<T>` | Remove(`IObserver<T>` observer) |  | 


## `MicroCoroutine`

Simple supports(only yield return null) lightweight, threadsafe coroutine dispatcher.
```csharp
public class UniRx.InternalUtil.MicroCoroutine

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | AddCoroutine(`IEnumerator` enumerator) |  | 
| `void` | Run() |  | 


## `ScheduledItem`

Abstract base class for scheduled work items.
```csharp
public class UniRx.InternalUtil.ScheduledItem
    : IComparable<ScheduledItem>

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `IDisposable` | Cancellation |  | 
| `TimeSpan` | DueTime | Gets the absolute time at which the item is due for invocation. | 
| `Boolean` | IsCanceled | Gets whether the work item has received a cancellation request. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Int32` | CompareTo(`ScheduledItem` other) | Compares the work item with another work item based on absolute time values. | 
| `Boolean` | Equals(`Object` obj) | Determines whether a ScheduledItem<TAbsolute> object is equal to the specified object. | 
| `Int32` | GetHashCode() | Returns the hash code for the current ScheduledItem<TAbsolute> object. | 
| `void` | Invoke() | Invokes the work item. | 


## `SchedulerQueue`

Efficient scheduler queue that maintains scheduled items sorted by absolute time.
```csharp
public class UniRx.InternalUtil.SchedulerQueue

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Int32` | Count | Gets the number of scheduled items in the scheduler queue. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `ScheduledItem` | Dequeue() | Dequeues the next work item from the scheduler queue. | 
| `void` | Enqueue(`ScheduledItem` scheduledItem) | Enqueues the specified work item to be scheduled. | 
| `ScheduledItem` | Peek() | Peeks the next work item in the scheduler queue. | 
| `Boolean` | Remove(`ScheduledItem` scheduledItem) | Removes the specified work item from the scheduler queue. | 


## `ThreadSafeQueueWorker`

```csharp
public class UniRx.InternalUtil.ThreadSafeQueueWorker

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | Enqueue(`Action<Object>` action, `Object` state) |  | 
| `void` | ExecuteAll(`Action<Exception>` unhandledExceptionCallback) |  | 


## `ThrowObserver<T>`

```csharp
public class UniRx.InternalUtil.ThrowObserver<T>
    : IObserver<T>

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | OnCompleted() |  | 
| `void` | OnError(`Exception` error) |  | 
| `void` | OnNext(`T` value) |  | 


