# [DDD Reading 2019](https://developerdeveloperdeveloper.com)  

13/10/19. Microsoft UK, Thames Valley Park, Reading. RG6 1WG

***


## Severless Architectural Patterns and Best Practices

Sana Sarjahani [LinkedIn](https://uk.linkedin.com/in/sanasarjahani)

***

## Building single page applications with ASP.NET Core 3.0 and Blazor

Marco De Sanctis [Twitter](https://twitter.com/search?q=%40crad77&src=typd&lang=en)

[Code](https://github.com/cradle77/BlazorMvvm)

Using MVVM for Blazor, including use of INotifyPropertyChanged on ViewModels.

Dependency injection - consider lifetimes to maintain state between page loads (transient vs scoped).

Binding controls to event handlers
* bind
* bind-value
* bind-value:  &lt;event name&gt;

Lists - use @key attribute so Blazor can distinguish list items.

Can run any NetStandard 2 code on client-side, e.g. [Polly](https://github.com/App-vNext/Polly) for retries, etc.

IDisposable - implement to clean up, e.g. when DOM has been modified by Javascript.

Migrating client-side Blazor app to be a server-side app:
* Add references to server-side project for client-side project.
* Add relevant dependencies in Startup.cs
* In appropriate place insert the client-side blazor app

***

## Dependency injection in ASP.NET Core. Why and How?

Don Wibier [Blog](https://community.devexpress.com/Blogs/donw/) [Twitter](https://twitter.com/@donwibier)

Method injection
* Decorate injected parameter with [FromServices]
* Useful for expensive services that might not be used at run time.

***

## Turbocharged: Writing high-performance C# and .NET Code

Steve Gordon [Blog](https://stevejgordon.co.uk) [Twitter](https://twitter.com/@stevejgordon)

Memory allocation
* Fast to allocate
* Slow to GC
* Reduce memory allocation

Performance
* Is contextual - is it 'fast enough'?
* vs maintainability
* vs readability

Optimisation cycle
* Measure - whole application looking for hot paths.
* Optimise - just do a small bit.
* Measure - check the optimisation.
* cycle again...

Measurement
* Visual Studio Diagnostic tools (but only measure in debug mode).
* [Benchmark](https://benchmarkdotnet.org) - used by Microsoft.

Span<T>
* provides view of memory - no allocation.
* e.g. Slice method
    * vary fast - constant time operation.
    * does not move things - just gives view of that slice.

Memory<T>
* Can live on heap.

ArrayPool
* [Adam Sitnik blog post](https://adamsitnik.com/Array-Pool/)

System.IO.Pipelines
* Used by Microsoft to improve Kestrel web server performance.
* Reader and Writer
* Sequence

ASP.NET Core 3.0 JSON APIs
* Used instead of Newtonsoft now.

Books
* Pro.NET Memory Management
* Pro.NET Benchmarking

***

## Functional C#

Simon J Painter. [Code](https://github.com/madSimonJ/FunctionalCSharp) [Twitter](https://twitter.com/@madSimonJ)
[Web](https://www.thecodepainter.co.uk/index)

Currying is possible in C#, but awkward.

Nuget - LanguageExt.

Resources:
* Book - Functional Programming in C# by Enrico Buonono.
* Video - Funtional C# by Kathleen Dollard.