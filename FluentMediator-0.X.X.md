## Messaging API

```c#
namespace FluentMediator
{
    public interface IMediator : Pipelines.Pipeline.IMediator,
        Pipelines.PipelineAsync.IMediator,
        Pipelines.CancellablePipelineAsync.IMediator { }
}

namespace FluentMediator.Pipelines.Pipeline
{
    public interface IMediator
    {
        void Publish(object request, string? pipelineName = null);
        TResult Send<TResult>(object request, string? pipelineName = null);
    }
}

namespace FluentMediator.Pipelines.PipelineAsync
{
    public interface IMediator
    {
        Task PublishAsync(object request, string? pipelineName = null);
        Task<TResult> SendAsync<TResult>(object request, string? pipelineName = null);
    }
}

namespace FluentMediator.Pipelines.CancellablePipelineAsync
{
    public interface IMediator
    {
        Task PublishAsync(object request, CancellationToken ct, string? pipelineName = null);
        Task<TResult> SendAsync<TResult>(object request, CancellationToken ct, string? pipelineName = null);
    }
}
```

### Exceptions

```c#
public class ReturnFunctionIsNullException : MediatorException { }
```

```c#
public class PipelineNotFoundException : MediatorException { }
```

```c#
public class NullRequestException : MediatorException { }
```

## Building Pipelines API

```c#
namespace FluentMediator
{
    public interface IPipelineProviderBuilder : Pipelines.Pipeline.IPipelineProviderBuilder,
        Pipelines.PipelineAsync.IPipelineProviderBuilder,
        Pipelines.CancellablePipelineAsync.IPipelineProviderBuilder
        {
            IPipelineBehavior<TRequest> On<TRequest>();
            IPipelineProvider Build();
        }

    public interface IPipelineProvider : Pipelines.Pipeline.IPipelineProvider,
        Pipelines.PipelineAsync.IPipelineProvider,
        Pipelines.CancellablePipelineAsync.IPipelineProvider { }
}
```

```c#
namespace FluentMediator.Pipelines
{
    public interface IPipelineBehavior<TRequest>
    {
        IPipelineBuilder<TRequest> Pipeline(string? pipelineName = null);
        IPipelineAsyncBuilder<TRequest> PipelineAsync(string? pipelineName = null);
        ICancellablePipelineAsyncBuilder<TRequest> CancellablePipelineAsync(string? pipelineName = null);
    }
}
```

```c#
namespace FluentMediator.Pipelines.Pipeline
{
    public interface IPipelineBuilder<TRequest> : IPipelineBuilder
    {
        IPipelineBuilder<TRequest> Call<THandler>(Action<THandler, TRequest> action);
        IPipeline Return<TResult, THandler>(Func<THandler, TRequest, TResult> func);
    }
}
```

```c#
namespace FluentMediator.Pipelines.CancellablePipelineAsync
{
    public interface ICancellablePipelineAsyncBuilder<TRequest> : ICancellablePipelineAsyncBuilder
    {
        ICancellablePipelineAsyncBuilder<TRequest> Call<THandler>(Func<THandler, TRequest, CancellationToken, Task> func);
        ICancellablePipelineAsync Return<TResult, THandler>(Func<THandler, TRequest, CancellationToken, Task<TResult>> func);
    }
}
```

```c#
namespace FluentMediator.Pipelines.PipelineAsync
{
    public interface IPipelineAsyncBuilder<TRequest> : IPipelineAsyncBuilder
    {
        IPipelineAsyncBuilder<TRequest> Call<THandler>(Func<THandler, TRequest, Task> func);
        IPipelineAsync Return<TResult, THandler>(Func<THandler, TRequest, Task<TResult>> func);
    }
}
```

### Exceptions

```c#
public class PipelineAlreadyExistsException : MediatorException { }
```