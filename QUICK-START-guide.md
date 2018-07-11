# Quick start on GenericBizRunner

This details all the steps you need to do to use the GenericBizRunner library.

*NOTE: There is a much longer article called [A library to run your business logic when using Entity Framework Core](http://www.thereformedprogrammer.net/a-library-to-run-your-business-logic-when-using-entity-framework-core/) which gives a more detailed account of how to use the GenericBizRunner library, with examples.*

## Assumed architecture
You can use any architecture you like, but in this quick start page I will refer to project/assembly by the names shown in this diagram
![Layered Architecture](https://github.com/JonPSmith/EfCore.GenericBizRunner/blob/master/LayeredArchitecture.png)

## 1. Install the following NuGet packages
1. [EfCore.GenericBizRunner](https://www.nuget.org/packages/EfCore.GenericBizRunner/) in the following projects/assemblies:
   1. **Bizlogic**: The project/assembly(s) that hold your business logic.
   2. **Presentation**: The ASP.NET Core project/assembly (for setup).
   3. **ServiceLayer**: The project/assembly(s) where you are going to create presentation-focused DTOs (see [Anti-corruption feature](https://github.com/JonPSmith/EfCore.GenericBizRunner/wiki/Anti-corruption-feature)).
1. **Presentation**: [AutoMapper.Extensions.Microsoft.DependencyInjection](https://www.nuget.org/packages/AutoMapper.Extensions.Microsoft.DependencyInjection/) in the project/assembly where you set up dependency injection.
1. **Presentation**: You most likely will need [Autofac.Extensions.DependencyInjection](https://www.nuget.org/packages/Autofac.Extensions.DependencyInjection/) in the project/assembly where you set up dependency injection.

## 2. Build your business logic using GenericBizRunner pattern (BizLogic Layer)
Your business logic has to:
1. Implement the [`IBizActionStatus`](https://github.com/JonPSmith/EfCore.GenericBizRunner/blob/master/GenericBizRunner/IBizActionStatus.cs) interface, which you can do by inheriting the 
[`BizActionStatus`](https://github.com/JonPSmith/EfCore.GenericBizRunner/blob/master/GenericBizRunner/BizActionStatus.cs) abstract class
2. It should have an interface for DI, and that interface should inherit from one of the 12 GenericBizRunner's `IGenericAction???` interface (see [What your interface looks like](https://github.com/JonPSmith/EfCore.GenericBizRunner/wiki/Writing-your-business-logic#what-your-interface-looks-like)).

See [Writing your Business Logic](https://github.com/JonPSmith/EfCore.GenericBizRunner/wiki/Writing-your-business-logic) for more.

## 3. Register everything into the Dependency Injection (DI) container (Presentation layer)
You have the option of registering with either .NET Core DI provider or [AutoFac](https://autofac.org/)

### Registering with .NET Core DI container 
1. Register GenericBizRunner with `services.RegisterGenericBizRunnerBasic<YourDbContext>();
2. Register AutoMapper with `services.AddAutoMapper();`
3. Register your business logic. I recommend my library [NetCore.AutoRegisterDi](https://github.com/JonPSmith/NetCore.AutoRegisterDi)

### Registering with AutoFac DI container you need to:
1. Register GenericBizRunner with `containerBuilder.RegisterModule(new BizRunnerDiModule<YourContext>());`
2. Register AutoMapper with `services.AddAutoMapper();`
3. Register your business logic. I recommend AutoFac's assembly scanning, e.g.  
builder.RegisterAssemblyTypes(GetType().Assembly).AsImplementedInterfaces();

See [Dependency Injection setup](https://github.com/JonPSmith/EfCore.GenericBizRunner/wiki/Dependency-Injection-setup) for more.

## 4. Create a BizRunner with your business logic (Presentation layer)
In places where you can inject via DI then if you wanted to run an synchronous business logic who's interface was `IMyBizLogic`, then you would use this signature: `IActionService<IMyBizLogic>`.  
For instance, if you were using an ASP.NET Core `Action` method inside a controller you could inject the BizRunner service using the `[FromService]` in the actions' parameter, e.g.
```c#
public IActionResult PlaceOrder(PlaceOrderInDto dto, 
    [FromServices]IActionService<IMyBizLogic> service)
```

## 5. Running the business logic (Presentation layer)
Assuming you have a variable called `service` with an instance of the BizRunner service, as setup by the last step, then you can run it by calling.
```c#
var order = service.RunBizAction<MyOutputClass>(myInputDtoInstance);
```
Or for async
```c#
var order = await service.RunBizActionAsync<MyOutputClass>(myInputDtoInstance);
```

*Note: there are different versions of the `RunBizAction` depending on whether the business logic has an input and/or an output. There are also async versions of the BizRunner service, e.g. `IActionServiceAsync<IMyBizLogicAsync>`.*

You can find out if the business logic ran successfully by testing the `service.Status.HasErrors` boolean property. You can access any errors via the `service.Status.Errors` property. if the business logic ran successfully the `service.Status.Message` will contain a sensible success message.

See [Running your business logic](https://github.com/JonPSmith/EfCore.GenericBizRunner/wiki/Running-your-business-logic) for more.
