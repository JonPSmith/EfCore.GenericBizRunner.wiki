GenericBizRunner is best used with Dependency Injection (DI). 
In this section I deal with.

* Registering GenericBizRunner with ASP.NET DI
* Registering the AutoMapper mappings
* Registering your business logic with DI

## Summary

GenericBizRunner needs DI container which is more capable than the standard ASP.NET Core DI container.
I use [AutoFac](https://autofac.org/) DI container, which works well with ASP.NET DI 
(see [Microsoft's docs](https://docs.microsoft.com/en-us/aspnet/core/fundamentals/dependency-injection#replacing-the-default-services-container) 
on using AutoFac with ASP.NET Core). You can see how I set up my `ExampleWebApp` by looking at its
[Startup.cs](https://github.com/JonPSmith/EfCore.GenericBizRunner/blob/master/ExampleWebApp/Startup.cs) class - look for the `#region GenericBizRunner parts` region.

*You can use other DI containers, but you will need to write some code to register GenericBizRunner. 
See [BizRunnerDiModule.cs](https://github.com/JonPSmith/EfCore.GenericBizRunner/blob/master/GenericBizRunner/Configuration/BizRunnerDiModule.cs) for AutoFac version*

## QUICK START - ASP.NET Core code examples
See [ConfigureService method in Startup class](https://github.com/JonPSmith/EfCore.GenericBizRunner/blob/master/ExampleWebApp/Startup.cs#L52-L58).

## Registering GenericBizRunner with ASP.NET DI
The GenericBizRunner library has two AutoFac modules which will register the GenericBizRunner services.

### BizRunnerDiModule<TDefaultDbContext>
This is the default registering module, which also registers the given `TDefaultDbContext` type to the EF Core type `DbContext`, as well as the `BizRunnerDiModuleBoundedContexts` version. You register this with AutoFac as follows, where `YourContext` is the application's DbContext to access your database.
```c#
containerBuilder.RegisterModule(new BizRunnerDiModule<YourContext>());
```

### BizRunnerDiModuleBoundedContexts
If you con't want to use a default DbContext then you can use the `BizRunnerDiModuleBoundedContexts` AutoFac module. This only registers the two-part BizRunner's, e.g. `IActionService<YourContext, IYourBizLogic>`. See [Using Bounded Contexts](#) for more on this.

*NOTE: You can also change the default configuration as part of the startup - see [Configuration options](https://github.com/JonPSmith/EfCore.GenericBizRunner/wiki/Configuration-options) for more. 

To register this Autofac modele you would use
```c#
containerBuilder.RegisterModule(new BizRunnerDiModuleBoundedContexts());
```

## Registering the AutoMapper mappings
The GenericBizRunner's `GenericAction(From\To)BizDto(Async)` classes, known as presentation-focused DTO, use AutoMapper to do the copying between the presentation-focused DTOs and the business-focused DTOs. You therefore need to regisiter these mappings with the DI.

I use the AutoMapper own .NET Core DI NuGet package `AutoMapper.Extensions.Microsoft.DependencyInjection`. And in the ASP.NET Startup class you use
```c#
services.AddAutoMapper(); 
```
See [this article](https://dotnetcoretutorials.com/2017/09/23/using-automapper-asp-net-core/) for more information.

## Registering your business logic with DI

Your business logic should have a interface (see [Your Business Logic](#)), 
and you need to register that interface with the DI. The easiest way to do this 
with AutoFac is by using AutoFac's [assembly scanning](http://autofaccn.readthedocs.io/en/latest/register/scanning.html?highlight=asimplementedinterfaces)
feature, e.g. 
create a class in your business logic project/assembly as below
```c#
public class BizLogicModule : AutoFac.Module
{
    protected override void Load(ContainerBuilder builder)
    {
        //Autowire the classes with interfaces
        builder.RegisterAssemblyTypes(this.GetType().Assembly).AsImplementedInterfaces();
    }
}
```
You can then register it with AutoFac with the following line of code
```c#
builder.RegisterModule(new BizLogicModule());
```


