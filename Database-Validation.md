The page is about how you can configure whether GenericBizRunner validates data written to the database or not. 

* Why GenericBizRunner validates by default
* How to change whether GenericBizRunner validates or not

## Why GenericBizRunner validates by default
EF Core's 'SaveChanges` 


By default, the GenericBizRunner will [validate](https://docs.microsoft.com/en-us/aspnet/core/mvc/models/validation)
all the entity classes added to updated when it calls EF Core's `SaveChanges` at the end of a business logic that inherits a `GenericAction` interface that contains the string `WriteDb`. This is different to EF Core, which does not validate data when `SaveChanges` is called (EF6.x did).