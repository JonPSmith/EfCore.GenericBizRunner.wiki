Not written yet. 

Basic idea: use the IActionService generic interface that takes two parts, e.g. `IActionService<TContext, TBizInstance>`. You provide the registered type of the DbContext you want to use with your business logic.

## What multiple DBContexts look like
![Bounded contexts](https://github.com/JonPSmith/EfCore.GenericBizRunner/blob/master/MultipleDbContextsFigure.png)
See my book, section 10.6.
