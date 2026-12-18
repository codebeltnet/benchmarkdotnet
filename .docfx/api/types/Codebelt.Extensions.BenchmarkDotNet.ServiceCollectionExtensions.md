---
uid: Codebelt.Extensions.BenchmarkDotNet.ServiceCollectionExtensions
example:
- *content
---
The following example registers a benchmark workspace through the non-generic `AddBenchmarkWorkspace` overload — which defaults to the built-in `BenchmarkWorkspace` implementation — and the generic `AddBenchmarkWorkspace<TWorkspace>` overload — which lets a consumer plug in a custom `IBenchmarkWorkspace` (here, a `FakeWorkspace` that simply returns an empty assembly set). Both overloads register the workspace and the resolved options as singletons, so any consumer can resolve `IBenchmarkWorkspace` and `BenchmarkWorkspaceOptions` straight from the built `IServiceProvider`.

```csharp
using System;
using System.IO;
using System.Reflection;
using Codebelt.Extensions.BenchmarkDotNet;
using Microsoft.Extensions.DependencyInjection;

namespace MyBenchmarks;

// a custom workspace registered through the generic overload
public sealed class FakeWorkspace : IBenchmarkWorkspace
{
    public Assembly[] LoadBenchmarkAssemblies() => Array.Empty<Assembly>();
    public void PostProcessArtifacts() { }
}

public static class Program
{
    public static void Main()
    {
        // default registration: registers BenchmarkWorkspace and the resolved options as singletons
        var services = new ServiceCollection();
        services.AddBenchmarkWorkspace(setup: o => o.BenchmarkProjectSuffix = "Benchmarks");
        using (var provider = services.BuildServiceProvider())
        {
            var defaultWorkspace = provider.GetRequiredService<IBenchmarkWorkspace>();
            var defaultOptions = provider.GetRequiredService<BenchmarkWorkspaceOptions>();
            Console.WriteLine($"default suffix: {defaultOptions.BenchmarkProjectSuffix}");
            Console.WriteLine($"default workspace is shared: {ReferenceEquals(defaultWorkspace, provider.GetRequiredService<IBenchmarkWorkspace>())}");
        }

        // generic registration: any IBenchmarkWorkspace implementation
        var typed = new ServiceCollection();
        typed.AddBenchmarkWorkspace<FakeWorkspace>(setup: o => o.RepositoryPath = Path.Combine(Path.GetTempPath(), "MyRepo"));
        using (var typedProvider = typed.BuildServiceProvider())
        {
            var customWorkspace = typedProvider.GetRequiredService<IBenchmarkWorkspace>();
            var customOptions = typedProvider.GetRequiredService<BenchmarkWorkspaceOptions>();
            Console.WriteLine($"custom assemblies: {customWorkspace.LoadBenchmarkAssemblies().Length}");
            Console.WriteLine($"custom repository: {customOptions.RepositoryPath}");
        }
    }
}
```

<!-- docfx-run-actions:start -->
<div class="docfx-run-actions" data-example-id="809bb00b341e220e9eaeeccc"><a href="~/run-actions/809bb00b341e220e9eaeeccc/native.ps1" data-transport="native">View Native Script</a> · <a href="~/run-actions/809bb00b341e220e9eaeeccc/docker.ps1" data-transport="docker">View Docker Script</a></div>
<!-- docfx-run-actions:end -->
