The GenericBizRunner is aimed at the ASP.NET Core framework, so that is where my examples will come from.
*It could be used in other applications, like Universal Windows Platform (UWP), but I haven't tried it*.
In this section I cover.

* Using Dependency Injection (DI) to access your business logic
* Using DI in ASP.NET Core to access your business logic
* Using the BizRunner service to run your business logic
* How to use the `service.Status` property

## QUICK START - ASP.NET Core code examples
* See [PlaceOrder Action](https://github.com/JonPSmith/EfCore.GenericBizRunner/blob/master/ExampleWebApp/Controllers/CheckoutController.cs#L57-L86).
* See [ChangeDelivery Action](https://github.com/JonPSmith/EfCore.GenericBizRunner/blob/master/ExampleWebApp/Controllers/OrdersController.cs#L59-L91).

## Using Dependency Injection (DI) to access your business logic
The GenericBizRunner is designed specifically to make it easy to access your business logic via DI.
A typical DI reference looks like this: `IActionService<IYourBizLogic>`, which is pretty simple.  
What that does is return an instance of the `ActionService`, with an instance of your business logic embedded in it (DI also injects all sorts of other things into these, like the application's DbContext, into these classes to make everything work).

## Using DI in ASP.NET Core to access your business logic
In ASP.NET Core you may be using a ASP.NET Core Controller with Actions, or a [Razor page web app](https://docs.microsoft.com/en-us/aspnet/core/tutorials/razor-pages/). Here are the two ways you can 
inject the `IActionService<IYourBizLogic>`
### ASP.NET Core Controller with Actions
You could inject the `IActionService<IYourBizLogic>` into the Controller's constructor, but I find that inefficient,
as you may be creating services that you don't need. I prefer to inject in as a parameter to the Action method that needs it. Here is an example (see the second line)
```c#
public IActionResult PlaceOrder(PlaceOrderInDto dto, 
    [FromServices]IActionService<IPlaceOrderAction> service)
    {
        //rest of code left out
```
### Razor page web app
Here you need to use the Razor command `@inject`. Here is an example from a razor page
```c#
using BizLogic.Orders;
using GenericBizRunner;
@model PlaceOrderInDto
@inject IActionService<IPlaceOrderAction> service
... etc.
```
## Using the BizRunner service to run your business logic
If we assume the instance of the `IActionService<IYourBizLogic>` is stored in the variable called `service`
then the three versions of the `RunBizAction` method (plus async versions with `IActionServiceAsync`) are:
1. **In and Out**: `var output = service.RunBizAction<OutClass>(input);`
2. **In only**: `service.RunBizAction(input);`
3. **Out only**: `var output = service.RunBizAction<OutClass>();`

You should use the one that is correct for your business logic - GenericBizRunner will throw an error if the
`RunBizAction` you use isn't right for your business logic interface.

## How to use the `service.Status` property
Once the BizRunner has finished the `service.Status` property contains various information, as shown below:
1. `service.Status.HasErrors`: This is true if there were errors, else false
2. `service.Status.Errors`: This contains the list of errors. Each error is of type 
[`ValidationResult`](https://msdn.microsoft.com/en-us/library/system.componentmodel.dataannotations.validationresult(v=vs.110).aspx), which has the error message, 
and an optional set of property names that the error refers to.
3. `service.Status.Message`: This is a string. If there are no errors it contains a success message, either set directly by your code, or using a default success message. If there are errors you get the message 
"Failed with n error(s)".

*NOTE: there is a useful extension method in the ExampleWebApp called [`CopyErrorsToModelState`](https://github.com/JonPSmith/EfCore.GenericBizRunner/blob/master/ExampleWebApp/Helpers/ValidationHelper.cs), which will copy any errors in the `Status` property into ASP.NET Core's `ModelState`, ready to show in the razor page.*