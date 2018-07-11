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
See [ConfigureService method in Startup class](https://github.com/JonPSmith/EfCore.GenericBizRunner/blob/master/ExampleWebApp/Startup.cs#L52-L58). This shows the AutoFac method, but you can also use the NET Core DI (see below).

## Registering GenericBizRunner with ASP.NET DI
The GenericBizRunner library supports both the NET Core DI container and also AutoFac.
All the registering takes an optional `IGenericBizRunnerConfig` instance that allows you to change/add to the BizRunners.

### NET Core Registering

1. The default registering extension method is `RegisterGenericBizRunnerBasic<TDefaultDbContext>()`, 
which works if you have one application DbContext. 
2. The other method `RegisterGenericBizRunnerMultiDbContext` is for cases where you have multiple application DbContexts. In that case you will use the `IActionService<YourContext, IYourBizLogic>`. That allows you to choose which DbContext should be used by the BizRunner.

### AutoFac Registering

The two matching extension methods for AutoFac are:

1. `containerBuilder.RegisterModule(new BizRunnerDiModule<YourContext>());`
2. `containerBuilder.RegisterModule(new BizRunnerDiModuleBoundedContexts());`

## Registering the AutoMapper mappings
The GenericBizRunner's `GenericAction(From\To)BizDto(Async)` classes, known as presentation-focused DTO, use AutoMapper to do the copying between the presentation-focused DTOs and the business-focused DTOs. You therefore need to regisiter these mappings with the DI.

I use the AutoMapper own .NET Core DI NuGet package `AutoMapper.Extensions.Microsoft.DependencyInjection`. And in the ASP.NET Startup class you use
```c#
services.AddAutoMapper(); 
```
See [this article](https://dotnetcoretutorials.com/2017/09/23/using-automapper-asp-net-core/) for more information.

## Registering your business logic with DI

Your business logic should have a interface (see [Your Business Logic](#)), 
and you need to register that interface with the DI. You have two options

### Register using NET Core DI container
I suggest  my library [NetCore.AutoRegisterDi](https://github.com/JonPSmith/NetCore.AutoRegisterDi).
See that project for documentation on how it works.

### Registering with AutoFac
AutoFac has an [assembly scanning](http://autofaccn.readthedocs.io/en/latest/register/scanning.html?highlight=asimplementedinterfaces)
feature, e.g. create a class in your business logic project/assembly as below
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


