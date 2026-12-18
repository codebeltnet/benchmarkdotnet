---
uid: Codebelt.Extensions.BenchmarkDotNet.BenchmarkWorkspace
example:
- *content
---
The following example creates an isolated tuning layout containing its own compiled benchmark assembly, discovers it with `BenchmarkWorkspace`, and moves a sample report from the results directory to the reports tuning directory. A real repository should build its benchmark project in Release for net10.0 before discovery. Post-processing moves reports and deletes the results directory, so run it only after the benchmark run finishes.

```csharp
using System;
using System.IO;
using System.Reflection;
using BenchmarkDotNet.Attributes;
using Codebelt.Extensions.BenchmarkDotNet;

namespace MyBenchmarks;

public static class Program
{
    public static void Main()
    {
        var repositoryPath = Path.Combine(Path.GetTempPath(), "benchmark-workspace-" + Guid.NewGuid().ToString("N"));
        var outputPath = Path.Combine(repositoryPath, "tuning", "Example", "bin", "Release", "net10.0");
        Directory.CreateDirectory(outputPath);
        try
        {
            File.Copy(Assembly.GetExecutingAssembly().Location, Path.Combine(outputPath, "Example.Benchmarks.dll"));
            var options = new BenchmarkWorkspaceOptions
            {
                RepositoryPath = repositoryPath,
                TargetFrameworkMoniker = "net10.0"
            };
            options.PostConfigureOptions();
            var workspace = new BenchmarkWorkspace(options);
            Console.WriteLine($"Loaded benchmark assemblies: {workspace.LoadBenchmarkAssemblies().Length}");

            var resultsPath = BenchmarkWorkspace.GetReportsResultsPath(options);
            Directory.CreateDirectory(resultsPath);
            File.WriteAllText(Path.Combine(resultsPath, "Example-report.md"), "Example report");
            workspace.PostProcessArtifacts();
            var reportPath = Path.Combine(BenchmarkWorkspace.GetReportsTuningPath(options), "Example-report.md");
            Console.WriteLine($"Report moved: {File.Exists(reportPath)}");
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
<div class="docfx-run-actions" data-example-id="f1629eb048a51753698d11a1"><a href="~/run-actions/f1629eb048a51753698d11a1/native.ps1" data-transport="native">View Native Script</a> · <a href="~/run-actions/f1629eb048a51753698d11a1/docker.ps1" data-transport="docker">View Docker Script</a></div>
<!-- docfx-run-actions:end -->
