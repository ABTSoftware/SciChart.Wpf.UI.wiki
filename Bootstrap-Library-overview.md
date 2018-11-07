The SciChart.UI.Bootstrap library provides a bootstrapper class which automatically discovers & registers types with a Unity Container, depending on attributes and various flags.

[NuGet Package](https://www.nuget.org/packages/SciChart.UI.Bootstrap/) 

## Dependencies for SciChart.UI.Bootstrap

* Log4Net 2.0.8
* Unity 5.8.11 

## Key Types Included in SciChart.UI.Bootstrap 

### ExportTypeAttribute 

An attribute used to decorate classes to denote them for automatic registration with the Unity Container. 

Some examples 

```
public interface IFoo
{
}

// This type is automatically registered with the Unity Container 
// Every time IFoo is resolved, you get a new instance
[ExportType(typeof(IFoo))]
public class Foo : IFoo
{
	// Any other reigstered dependency can go in the constructor
	public Foo(IUnityContainer container)
	{
	}
}

public interface IBar
{
}

// This type is automatically registered as a Singleton with the Unity Container 
// Every time IBar is resolved, you get the same instance 
[ExportType(typeof(IBar), CreateAs.Singleton)]
public class Bar : IBar
{
	// Any other reigstered dependency can go in the constructor
	public Bar(IUnityContainer container)
	{
	}
}

public interface IFooBar
{
}

// This type is automatically registered as a Singleton and resolved by name 
// Every time IFooBar is resolved with name="FooBar", 
// e.g. container.Resolve<IFooBar>("FooBar") 
// you get the same instance 
[ExportType(typeof(IFooBar), CreateAs.Singleton, DataMode.Any, "FooBar")]
public class Foobar : IFooBar
{
	// Any other reigstered dependency can go in the constructor
	public Foobar(IUnityContainer container)
	{
	}
}
```

### AbtBootstrapper

A bootstrapper class which can bse used to discover types in your application to register with the Unity Container, decovered with the [ExportType] attribute. 

### AttributedTypeDiscoveryService

### AutoAssemblyDiscovery

### ExplicitAssemblyDiscovery





