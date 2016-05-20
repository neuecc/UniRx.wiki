## `CatchObservable<T>`

```csharp
public class UniRx.Operators.CatchObservable<T>
    : OperatorObservableBase<T>, IObservable<T>, IOptimizedObservable<T>

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `IDisposable` | SubscribeCore(`IObserver<T>` observer, `IDisposable` cancel) |  | 


## `CatchObservable<T, TException>`

```csharp
public class UniRx.Operators.CatchObservable<T, TException>
    : OperatorObservableBase<T>, IObservable<T>, IOptimizedObservable<T>

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `IDisposable` | SubscribeCore(`IObserver<T>` observer, `IDisposable` cancel) |  | 


## `ConcatObservable<T>`

```csharp
public class UniRx.Operators.ConcatObservable<T>
    : OperatorObservableBase<T>, IObservable<T>, IOptimizedObservable<T>

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `IObservable<T>` | Combine(`IEnumerable<IObservable<T>>` combineSources) |  | 
| `IDisposable` | SubscribeCore(`IObserver<T>` observer, `IDisposable` cancel) |  | 


## `DoObservable<T>`

```csharp
public class UniRx.Operators.DoObservable<T>
    : OperatorObservableBase<T>, IObservable<T>, IOptimizedObservable<T>

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `IDisposable` | SubscribeCore(`IObserver<T>` observer, `IDisposable` cancel) |  | 


## `DoObserverObservable<T>`

```csharp
public class UniRx.Operators.DoObserverObservable<T>
    : OperatorObservableBase<T>, IObservable<T>, IOptimizedObservable<T>

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `IDisposable` | SubscribeCore(`IObserver<T>` observer, `IDisposable` cancel) |  | 


## `DoOnCancelObservable<T>`

```csharp
public class UniRx.Operators.DoOnCancelObservable<T>
    : OperatorObservableBase<T>, IObservable<T>, IOptimizedObservable<T>

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `IDisposable` | SubscribeCore(`IObserver<T>` observer, `IDisposable` cancel) |  | 


## `DoOnCompletedObservable<T>`

```csharp
public class UniRx.Operators.DoOnCompletedObservable<T>
    : OperatorObservableBase<T>, IObservable<T>, IOptimizedObservable<T>

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `IDisposable` | SubscribeCore(`IObserver<T>` observer, `IDisposable` cancel) |  | 


## `DoOnErrorObservable<T>`

```csharp
public class UniRx.Operators.DoOnErrorObservable<T>
    : OperatorObservableBase<T>, IObservable<T>, IOptimizedObservable<T>

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `IDisposable` | SubscribeCore(`IObserver<T>` observer, `IDisposable` cancel) |  | 


## `DoOnSubscribeObservable<T>`

```csharp
public class UniRx.Operators.DoOnSubscribeObservable<T>
    : OperatorObservableBase<T>, IObservable<T>, IOptimizedObservable<T>

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `IDisposable` | SubscribeCore(`IObserver<T>` observer, `IDisposable` cancel) |  | 


## `DoOnTerminateObservable<T>`

```csharp
public class UniRx.Operators.DoOnTerminateObservable<T>
    : OperatorObservableBase<T>, IObservable<T>, IOptimizedObservable<T>

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `IDisposable` | SubscribeCore(`IObserver<T>` observer, `IDisposable` cancel) |  | 


## `FinallyObservable<T>`

```csharp
public class UniRx.Operators.FinallyObservable<T>
    : OperatorObservableBase<T>, IObservable<T>, IOptimizedObservable<T>

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `IDisposable` | SubscribeCore(`IObserver<T>` observer, `IDisposable` cancel) |  | 


## `FromEventObservable`

```csharp
public class UniRx.Operators.FromEventObservable
    : OperatorObservableBase<Unit>, IObservable<Unit>, IOptimizedObservable<Unit>

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `IDisposable` | SubscribeCore(`IObserver<Unit>` observer, `IDisposable` cancel) |  | 


## `FromEventObservable_<T>`

```csharp
public class UniRx.Operators.FromEventObservable_<T>
    : OperatorObservableBase<T>, IObservable<T>, IOptimizedObservable<T>

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `IDisposable` | SubscribeCore(`IObserver<T>` observer, `IDisposable` cancel) |  | 


## `FromEventObservable<TDelegate>`

```csharp
public class UniRx.Operators.FromEventObservable<TDelegate>
    : OperatorObservableBase<Unit>, IObservable<Unit>, IOptimizedObservable<Unit>

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `IDisposable` | SubscribeCore(`IObserver<Unit>` observer, `IDisposable` cancel) |  | 


## `FromEventObservable<TDelegate, TEventArgs>`

```csharp
public class UniRx.Operators.FromEventObservable<TDelegate, TEventArgs>
    : OperatorObservableBase<TEventArgs>, IObservable<TEventArgs>, IOptimizedObservable<TEventArgs>

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `IDisposable` | SubscribeCore(`IObserver<TEventArgs>` observer, `IDisposable` cancel) |  | 


## `FromEventPatternObservable<TDelegate, TEventArgs>`

```csharp
public class UniRx.Operators.FromEventPatternObservable<TDelegate, TEventArgs>
    : OperatorObservableBase<EventPattern<TEventArgs>>, IObservable<EventPattern<TEventArgs>>, IOptimizedObservable<EventPattern<TEventArgs>>

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `IDisposable` | SubscribeCore(`IObserver<EventPattern<TEventArgs>>` observer, `IDisposable` cancel) |  | 


## `MergeObservable<T>`

```csharp
public class UniRx.Operators.MergeObservable<T>
    : OperatorObservableBase<T>, IObservable<T>, IOptimizedObservable<T>

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `IDisposable` | SubscribeCore(`IObserver<T>` observer, `IDisposable` cancel) |  | 


## `OperatorObservableBase<T>`

```csharp
public abstract class UniRx.Operators.OperatorObservableBase<T>
    : IObservable<T>, IOptimizedObservable<T>

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Boolean` | IsRequiredSubscribeOnCurrentThread() |  | 
| `IDisposable` | Subscribe(`IObserver<T>` observer) |  | 
| `IDisposable` | SubscribeCore(`IObserver<T>` observer, `IDisposable` cancel) |  | 


## `OperatorObserverBase<TSource, TResult>`

```csharp
public abstract class UniRx.Operators.OperatorObserverBase<TSource, TResult>
    : IDisposable, IObserver<TSource>

```

Fields

| Type | Name | Summary | 
| --- | --- | --- | 
| `IObserver<TResult>` | observer |  | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | Dispose() |  | 
| `void` | OnCompleted() |  | 
| `void` | OnError(`Exception` error) |  | 
| `void` | OnNext(`TSource` value) |  | 


## `SwitchObservable<T>`

```csharp
public class UniRx.Operators.SwitchObservable<T>
    : OperatorObservableBase<T>, IObservable<T>, IOptimizedObservable<T>

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `IDisposable` | SubscribeCore(`IObserver<T>` observer, `IDisposable` cancel) |  | 


