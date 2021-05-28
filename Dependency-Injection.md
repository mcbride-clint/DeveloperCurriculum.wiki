Dependency Injection is a design pattern to help allow create [Inversion of Control](https://docs.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles#dependency-inversion) within your application classes and dependencies.
That is the lower level parts of your application depend on higher level abstractions instead of your higher level classes depending on the lower level instances.
This helps to loosely couple your application classes and can help promote testability and code reuse.
The key to allowing for this is to properly utilize [Interfaces](Interfaces) at the edges of application layers.

## The Issue

For Example, if you have a `UserService` class that can save users to the database, the easiest thing to do is to write the call to the database right there is the Save Users function.

```csharp

public class UserService {
  public void SaveUsers(IEnumerable<User> users {
    // Psuedo Database code
    var dbConnection = new DataBaseConnection(DBHelper.GetConnectionString());
    dbConnection.InsertAll(users);
  }
}

```

As your application grows, you will likely begin to notice that you may want to reuse that saving logic you you separate it out into a `UserRepository` class to handle that.
Now your `UserService` has a direct dependency on the `UserRepository` and in turn the specific database implementation as well.
This locks away the capability of an Unit Testing and locks your `UserService` into your database.

```csharp

public class UserService {
  public void SaveUsers(IEnumerable<User> users {
    var repo = new UserRepository();
    repo.SaveUsers(users);
  }
}

public class UserRepository {
  public void SaveUsers(IEnumerable<User> users {
    // Psuedo Database code
    var dbConnection = new DataBaseConnection(DBHelper.GetConnectionString());
    dbConnection.InsertAll(users);
  }
}

```

To invert the dependency, you would create an `IUserRepository` interface that the `UserRepository` will implement.
Then the `UserService` uses uses that Interface within it's methods.

```csharp

public class UserService {
  public void SaveUsers(IEnumerable<User> users {
    IUserRepository repo = new UserRepository();
    repo.SaveUsers(users);
  }
}

public interface IUserRepository {
  void SaveUsers(<IEnumerableUsers> users);
}

public class UserRepository : IUserRepository {
  public void SaveUsers(IEnumerable<User> users {
    // Psuedo Database code
    var dbConnection = new DataBaseConnection(DBHelper.GetConnectionString());
    dbConnection.InsertAll(users);
  }
}

```

This may not look like it buys you very much in terms of functionality and actually makes your code more complicated for little benefit.
This is where Dependency Injection comes in to simplify creating implementations for your interfaces.

## Dependency Injection

Historically, .Net Framework did not provide any support for Dependency Injection and relied on 3rd party providers such as Ninject and Unity.
these providers often had to create their own custom solution to hook the capabilities into WebForms, MVC, etc.
When refactoring for .Net Core, Microsoft added in Interfaces for 3rd parties to create their own frameworks that will hook in seamlessly to applications.
Microsoft also created a basic implementation that will suffice in most circumstances.



## See Also

* Microsoft Docs - Dependency Injection - https://docs.microsoft.com/en-us/aspnet/core/fundamentals/dependency-injection?view=aspnetcore-5.0
* Pluralsight Course - Getting Started with Dependency Injection - https://app.pluralsight.com/library/courses/using-dependency-injection-on-ramp/table-of-contents
* Pluralsight Course - Dependency Injection in .Net Core - https://app.pluralsight.com/library/courses/aspdotnet-core-dependency-injection/table-of-contents
* Pluralsight Course - Encapsulation and SOLID - https://app.pluralsight.com/library/courses/encapsulation-solid/table-of-contents