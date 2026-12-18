---
uid: Codebelt.Extensions.BenchmarkDotNet.Console.BenchmarkProgram
example:
- *content
---
The following self-contained host lists a benchmark using `BenchmarkProgram.RunAsync`. It copies its own compiled assembly, which contains `ExampleBenchmark`, into a temporary tuning layout so that workspace discovery can find it. In a real repository, build the benchmark project in Release for net10.0 and set `RepositoryPath` to that repository instead. The `--list flat` argument lists benchmarks without running measurements.

```csharp
using System;
using System.IO;
using System.Reflection;
using System.Threading.Tasks;
using BenchmarkDotNet.Attributes;
using Codebelt.Extensions.BenchmarkDotNet;
using Codebelt.Extensions.BenchmarkDotNet.Console;

namespace MyBenchmarks;

public static class Program
{
    public static async Task Main()
    {
        var repositoryPath = Path.Combine(Path.GetTempPath(), "benchmark-host-" + Guid.NewGuid().ToString("N"));
        var outputPath = Path.Combine(repositoryPath, "tuning", "Example", "bin", "Release", "net10.0");
        Directory.CreateDirectory(outputPath);
        try
        {
            File.Copy(Assembly.GetExecutingAssembly().Location, Path.Combine(outputPath, "Example.Benchmarks.dll"));
            await BenchmarkProgram.RunAsync(new[] { "--list", "flat" }, setup: options =>
            {
                options.RepositoryPath = repositoryPath;
                options.TargetFrameworkMoniker = "net10.0";
                options.BenchmarkProjectSuffix = "Benchmarks";
                options.AllowDebugBuild = false;
            });
        }
        finally
        {
            Directory.Delete(repositoryPath, recursive: true);
        }
    }
}

public class ExampleBenchmark
{
    [Benchmark]
    public int Add() => 1 + 2;
}
```

<!-- docfx-run-actions:start -->
<div class="docfx-run-actions" data-example-id="774e803398cb9e49097c51e6"><a href="~/run-actions/774e803398cb9e49097c51e6/native.ps1" data-transport="native">View Native Script</a> · <a href="~/run-actions/774e803398cb9e49097c51e6/docker.ps1" data-transport="docker">View Docker Script</a></div>
<!-- docfx-run-actions:end -->
