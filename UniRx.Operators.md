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


