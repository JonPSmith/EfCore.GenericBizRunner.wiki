This section covers

* What your business logic looks like
* What your interface looks like
* Registering errors and a success message

## QUICK START - ASP.NET Core code examples
* See [PlaceOrderAction](https://github.com/JonPSmith/EfCore.GenericBizRunner/blob/master/BizLogic/Orders/Concrete/PlaceOrderAction.cs).
* See [ChangeDeliveryAction](https://github.com/JonPSmith/EfCore.GenericBizRunner/blob/master/BizLogic/Orders/Concrete/ChangeDeliveryAction.cs).

## What your business logic looks like
Your business logic has to:
1. Implement the [`IBizActionStatus`](https://github.com/JonPSmith/EfCore.GenericBizRunner/blob/master/GenericBizRunner/IBizActionStatus.cs) interface, which you can do by inheriting the 
[`BizActionStatus`](https://github.com/JonPSmith/EfCore.GenericBizRunner/blob/master/GenericBizRunner/BizActionStatus.cs) abstract class
2. It should have an interface for DI, and that interface should inherit from one of the 12 GenericBizRunner's `IGenericAction...` interface (see [list of GenericBizRunner interfaces](#the-list-of-genericbizrunner-interfaces)).
3. It can optionally registers errors, and/or set a success message (see [Registering errors and a success message](#registering-errors-and-a-success-message)).

Below is an image with a simple piece of business logic code with explanations of each part. 
You can access the code used in this diagram at [BizActionInOut](https://github.com/JonPSmith/EfCore.GenericBizRunner/blob/master/TestBizLayer/Actions/Concrete/BizActionInOut.cs).

![Business class diagram](https://github.com/JonPSmith/EfCore.GenericBizRunner/blob/master/ExampleBizCode.png)

## What your interface looks like
Each business logic class you want to call should have its own interface.  
That interface must inherit one of the 12 GenericBizRunner interfaces. The BizRunner uses this to decode the pattern, In/Out types, sync/async and whether to called `SaveChanges`.
So, for the `BizActionInOut.cs` class in the figure you would have an interface file that looks like this.
```c#
    public interface IBizActionInOut : 
        IGenericAction<BizDataIn, BizDataOut>
    {}
```

### The list of GenericBizRunner interfaces


| **Interface** | **In** | **Out** | **Async?** | **Write to Db** |
| --- | :---: | :---: | :---: | :---: |
| IGenericAction&lt;TIn, TOut&gt; | :white_check_mark: | :white_check_mark: | :x: | :x: |
| IGenericActionAsync&lt;TIn, TOut&gt; | :white_check_mark: | :white_check_mark: | :white_check_mark: | :x: |
| IGenericActionWriteDb&lt;TIn, TOut&gt; | :white_check_mark: | :white_check_mark: | :x: | :white_check_mark: |
| IGenericActionWriteDbAsync&lt;TIn, TOut&gt; | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
|   |   |   |   |   |
| IGenericActionInOnly&lt;TIn&gt; | :white_check_mark: | :x: | :x: | :x: |
| IGenericActionInOnlyAsync&lt;TIn&gt; | :white_check_mark: | :x: | :white_check_mark: | :x: |
| IGenericActionInOnlyWriteDb&lt;TIn&gt; | :white_check_mark: | :x: | :x: | :white_check_mark: |
| IGenericActionInOnlyWriteDbAsync&lt;TIn&gt; | :white_check_mark: | :x: | :white_check_mark: | :white_check_mark: |
|   |   |   |   |   |
| IGenericActionOutOnly&lt;TOut&gt; | :x: | :white_check_mark: | :x: | :x: |
| IGenericActionOutOnlyAsync&lt;TOut&gt; | :x: | :white_check_mark: | :white_check_mark: | :x: |
| IGenericActionOutOnlyWriteDb&lt;TOut&gt; | :x: | :white_check_mark: | :x: | :white_check_mark: |
| IGenericActionOutOnlyWriteDbAsync&lt;TOut&gt; | :x: | :white_check_mark: | :white_check_mark: | :white_check_mark: |

## Registering errors and a success message
The `IBizActionStatus` defines a number of methods and properties you can use to set the status of this run of the business logic. These include
1 Registering an error
2 Checking if there have been any errors
3 Setting a success message

You can find an example of 1 and 3 in the
[BizActionInOut](https://github.com/JonPSmith/EfCore.GenericBizRunner/blob/master/TestBizLayer/Actions/Concrete/BizActionInOut.cs). class. 

Must are obvious, 

