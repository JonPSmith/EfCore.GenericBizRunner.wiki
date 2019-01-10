For standard applications you typically have one EF Core DbContext that covers the whole of the database. All your code uses that single DbContext to access the database. But in more complex/larger applications you might want to apply the Domain-Driven Design (DDD) concept called [Bounded Contexts](https://martinfowler.com/bliki/BoundedContext.html). 

## What multiple DbContexts look like

There are lots of [sub-concepts of DDD's Bounded Context](https://codeburst.io/ddd-strategic-patterns-how-to-define-bounded-contexts-2dc70927976e), but here I want to focus on using multiple DbContexts to cover one, or many databases. 
The diagram below, taken from section 10.6 of my book ["Entity Framework Core in Action"](http://bit.ly/2m8KRAZ) shows one database covered by multiple DbContexts

![Bounded contexts](https://github.com/JonPSmith/EfCore.GenericBizRunner/blob/master/MultipleDbContextsFigure.png)

## How to use GenericBizRunner with multiple DbContexts

You need to do two things:
1. Setup GenericBizRunner: typically via NET Core's dependency injection (DI) provider (there is a NonDi approach too for serverless).
2. Get a instance of GenericBizRunner's `ActionService`/`ActionServiceAsync`.
3. Write your business logic in the normal way.

### 1. Setup GenericBizRunner in ASP.NET Core
In the `ConfigureServices` method inside the `Startup` class you should call the following method (V3)
```csharp
services.RegisterGenericBizRunnerMultiDbContext(
    Assembly.GetAssembly(typeof(WebChangeDeliveryDto)), 
    ... other assemblies that contain DTOs );
```

*NOTE: You can register both the single version of GenericBizRunner AND the MultiDbContext version of GenericBizRunner - they can work alongside each other.*

### 2. Calling GenericBizRunner in ASP.NET Controller 
Here is an example of injecting a multi-DbContext version of the `ActionService`. You define the DbContext that you want to use with this action.

```c#
public IActionResult PlaceOrder(PlaceOrderInDto dto, 
    [FromServices]IActionService<MyDbContext1, IPlaceOrderAction> service)
{
    //rest of code left out
```

### 3. Your business logic
There is no change to your business logic to work with GenericBizRunner's multi-DbContext system (see [writing your business logic](https://github.com/JonPSmith/EfCore.GenericBizRunner/wiki/Writing-your-business-logic). You just have to make sure your business logic uses the same DbContext type that you used in the `IActionService<TDbContext, TBizInstance>` DI call. 



