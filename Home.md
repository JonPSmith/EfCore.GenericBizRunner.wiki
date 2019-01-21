# EFCore.GenericBizRunner library

GenericBizRunner is a library to help write and run business logic that is using Entity Framework Core (EF Core) library for database accesses, normally in an ASP.NET Core web application. See [Readme](https://github.com/JonPSmith/EfCore.GenericBizRunner/blob/master/README.md#why-did-i-write-this-library) for why this library was written.

## Docs to understand things
* [A library to run your business logic when using Entity Framework Core](http://www.thereformedprogrammer.net/a-library-to-run-your-business-logic-when-using-entity-framework-core/) article (good overview).
* [How to write good, testable ASP.NET Core Web API code quickly](https://www.thereformedprogrammer.net/how-to-write-good-testable-asp-net-core-web-api-code-quickly/) article on the [EfCore.GenericServices.AspNetCore](https://github.com/JonPSmith/EfCore.GenericServices) library, which helps with error handling and Web API responses.
* [Wrapping your business logic with anti-corruption layers](https://www.thereformedprogrammer.net/wrapping-your-business-logic-with-anti-corruption-layers-net-core/) article on the anti-corruption feature.
* [Writing your business logic](https://github.com/JonPSmith/EfCore.GenericBizRunner/wiki/Writing-your-business-logic) in the Wiki.
* [Running your business logic](https://github.com/JonPSmith/EfCore.GenericBizRunner/wiki/Running-your-business-logic) in the Wiki.
* [Anti corruption layer feature](https://github.com/JonPSmith/EfCore.GenericBizRunner/wiki/Anti-corruption-feature) in the Wiki.

*NOTE: If you own my book [Entity Framework Core in action](http://bit.ly/2m8KRAZ), then read chapter 4.*

I also suggest you clone this repo and press F5. This will start the example application (takes some seconds the first time as it is creating the database). The business logic examples can be found by a) going though the process of buying a book, and b) changing the delivery date of an order.

## Docs to set up and use GenericBizRunner 
* [QUICK START guide](https://github.com/JonPSmith/EfCore.GenericBizRunner/wiki/QUICK-START-guide) in the Wiki.
* [Dependency Injection setup](https://github.com/JonPSmith/EfCore.GenericBizRunner/wiki/Dependency-Injection-setup) in the Wiki.
* [Database Validation](https://github.com/JonPSmith/EfCore.GenericBizRunner/wiki/Database-Validation) in the wiki.
* [Configuration options](https://github.com/JonPSmith/EfCore.GenericBizRunner/wiki/Configuration-options) in the Wiki.
* [Using multiple DbContexts](https://github.com/JonPSmith/EfCore.GenericBizRunner/wiki/Using-multiple-DbContexts) in the Wiki.




