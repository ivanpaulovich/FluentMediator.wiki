## Messaging API

### IMediator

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

## Build Pipeline API

### IMediatorBuilder

```c#
public interface IMediatorBuilder
{
    IPipelineBuilder<TRequest> On<TRequest>();
    Pipeline<TRequest> AddPipeline<TRequest>(Pipeline<TRequest> pipeline);
    AsyncPipeline<TRequest> AddAsyncPipeline<TRequest>(AsyncPipeline<TRequest> asyncPipeline);
    CancellablePipeline<TRequest> AddCancellablePipeline<TRequest>(CancellablePipeline<TRequest> cancellablePipeline);
    IMediator Build(GetService getService);
}
```
### IPipelineBuilder

```c#
public interface IPipelineBuilder<TRequest>
{
    Pipeline<TRequest> Pipeline();
    AsyncPipeline<TRequest> AsyncPipeline();
    CancellablePipeline<TRequest> CancellablePipeline();
}
```

## Exceptions

### class MediatorException : Exception

### class PipelineAlreadyExistsException : MediatorException

### class PipelineNotFoundException : MediatorException

### class ReturnFunctionIsNullException : MediatorException