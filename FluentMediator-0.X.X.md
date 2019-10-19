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

### IPipelinesBuilder

```c#
public interface IPipelineProviderBuilder
{
    IPipelineBehavior<TRequest> On<TRequest>();
    IPipelineBuilder Add(IPipelineBuilder pipeline);
    IAsyncPipelineBuilder Add(IAsyncPipelineBuilder asyncPipeline);
    ICancellablePipelineBuilder Add(ICancellablePipelineBuilder cancellablePipeline);
    IPipelineProvider Build();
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
public interface IPipelineBuilder<TRequest> : IPipelineBuilder
{
    IPipelineBuilder<TRequest> Call<THandler>(Action<THandler, TRequest> action);
    IPipeline Return<TResult, THandler>(Func<THandler, TRequest, TResult> func);
}

public interface IPipelineBuilder
{
    IPipeline Build();
}
```

### IAsyncPipelineBuilder

```c#
public interface IAsyncPipelineBuilder<TRequest> : IAsyncPipelineBuilder
{
    IAsyncPipelineBuilder<TRequest> Call<THandler>(Func<THandler, TRequest, Task> func);
    IAsyncPipeline Return<TResult, THandler>(Func<THandler, TRequest, Task<TResult>> func);
}

public interface IAsyncPipelineBuilder
{
    IAsyncPipeline Build();
}
```

### ICancellablePipelineBuilder

```c#
public interface ICancellablePipelineBuilder<TRequest> : ICancellablePipelineBuilder
{
    ICancellablePipelineBuilder<TRequest> Call<THandler>(Func<THandler, TRequest, CancellationToken, Task> func);
    ICancellablePipeline Return<TResult, THandler>(Func<THandler, TRequest, CancellationToken, Task<TResult>> func);
}

public interface ICancellablePipelineBuilder
{
    ICancellablePipeline Build();
}
```

### Pipelines

```c#
public interface IPipeline
{
    Type RequestType { get; }
    void Publish(GetService getService, object request);
    TResult Send<TResult>(GetService getService, object request);
}

public interface IAsyncPipeline
{
    Type RequestType { get; }
    Task PublishAsync(GetService getService, object request);
    Task<TResult> SendAsync<TResult>(GetService getService, object request);
}

public interface ICancellablePipeline
{
    Type RequestType { get; }
    Task PublishAsync(GetService getService, object request, CancellationToken cancellationToken);
    Task<TResult> SendAsync<TResult>(GetService getService, object request, CancellationToken cancellationToken);
}
```

### IPipelinesProvider

```c#
public interface IPipelineProvider
{
    IPipeline GetPipeline(Type requestType);
    IAsyncPipeline GetAsyncPipeline(Type requestType);
    ICancellablePipeline GetCancellablePipeline(Type requestType);
}
```

### Exceptions

```c#
public class PipelineAlreadyExistsException : MediatorException { }
```