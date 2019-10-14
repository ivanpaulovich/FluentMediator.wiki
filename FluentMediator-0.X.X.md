## Messaging API

```c#
public interface IMediator : IPipelineMediator, IAsyncPipelineMediator, ICancellablePipelineMediator
{
    GetService GetService { get; }
}
```

```c#
public interface IPipelineMediator
{
    void Publish(object request);
    TResult Send<TResult>(object request);
}
```

```c#
public interface ICancellablePipelineMediator
{
    Task PublishAsync(object request, CancellationToken ct);
    Task<TResult> SendAsync<TResult>(object request, CancellationToken ct);
}
```

```c#
public interface IAsyncPipelineMediator
{
    Task PublishAsync(object request);
    Task<TResult> SendAsync<TResult>(object request);
}
```

### Exceptions

```c#
public class ReturnFunctionIsNullException : MediatorException { }
```

```c#
public class PipelineNotFoundException : MediatorException { }
```

## Building Pipelines API

### IMediatorBuilder

```c#
public interface IMediatorBuilder
{
    IPipelineBehavior<TRequest> On<TRequest>();
    IMediator Build(GetService getService);

    // Should be removed from the public interface

    IPipelineBuilder<TRequest> AddPipeline<TRequest>(Pipeline<TRequest> pipeline); 
    IAsyncPipelineBuilder<TRequest> AddAsyncPipeline<TRequest>(AsyncPipeline<TRequest> asyncPipeline);
    ICancellablePipelineBuilder<TRequest> AddCancellablePipeline<TRequest>(CancellablePipeline<TRequest> cancellablePipeline);
    //
}
```
### IPipelineBehavior

```c#
public interface IPipelineBehavior<TRequest>
{
    IPipelineBuilder<TRequest> Pipeline(string pipelineName = null);
    IAsyncPipelineBuilder<TRequest> AsyncPipeline(string pipelineName = null);
    ICancellablePipelineBuilder<TRequest> CancellablePipeline(string pipelineName = null);
}
```

### IPipelineBuilder

```c#
public interface IPipelineBuilder<TRequest>
{
    IPipelineBuilder<TRequest> Call<THandler>(Action<THandler, TRequest> action);
    IMediatorBuilder Return<TResult, THandler>(Func<THandler, TRequest, TResult> func);
    IMediatorBuilder Build();
}
```

### IAsyncPipelineBuilder

```c#
public interface IAsyncPipelineBuilder<TRequest>
{
    IAsyncPipelineBuilder<TRequest> Call<THandler>(Func<THandler, TRequest, Task> func);
    IMediatorBuilder Return<TResult, THandler>(Func<THandler, TRequest, Task<TResult>> func);
    IMediatorBuilder Build();
}
```

### ICancellablePipelineBuilder

```c#
public interface ICancellablePipelineBuilder<TRequest>
{
    ICancellablePipelineBuilder<TRequest> Call<THandler>(Func<THandler, TRequest, CancellationToken, Task> func);
    IMediatorBuilder Return<TResult, THandler>(Func<THandler, TRequest, CancellationToken, Task<TResult>> func);
    IMediatorBuilder Build();
}
```

### Exceptions

```c#
public class PipelineAlreadyExistsException : MediatorException { }
```