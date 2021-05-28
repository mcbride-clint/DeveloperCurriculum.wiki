Microsoft introduced a new way to handle configuration entries to be less windows specific and extendable.  
A `ConfigurationBuilder` object allows you to add `ConfigurationProvider` objects that will assemble all found entries in a `Configuration` object.
Providers that are added last take priority and will override entries that are added earlier.

Configuration providers read configuration data from key-value pairs using a variety of configuration sources:

* Settings files, such as appsettings.json
* Environment variables
* Azure Key Vault
* Azure App Configuration
* Command-line arguments
* Custom providers, installed or created
* Directory files
* In-memory .NET objects

## appsettings.json

Default configuration values are stored in an appsettings.json file in json format. 

Example File:

```csharp

{
  "Position": {
    "Title": "Editor",
    "Name": "Joe Smith"
  },
  "MyKey":  "My appsettings.json Value",
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft": "Warning",
      "Microsoft.Hosting.Lifetime": "Information"
    }
  },
  "AllowedHosts": "*"
}

```

## Accessing Configuration Data

```csharp

public class TestModel : PageModel
{
    // requires using Microsoft.Extensions.Configuration;
    private readonly IConfiguration Configuration;

    public TestModel(IConfiguration configuration) // Injected configuration object
    {
        Configuration = configuration;
    }

    public ContentResult OnGet()
    {
        var myKeyValue = Configuration["MyKey"];
        var title = Configuration["Position:Title"];
        var name = Configuration["Position:Name"];
        var defaultLogLevel = Configuration["Logging:LogLevel:Default"];


        return Content($"MyKey value: {myKeyValue} \n" +
                       $"Title: {title} \n" +
                       $"Name: {name} \n" +
                       $"Default Log Level: {defaultLogLevel}");
    }
}

```

# Options


```

## See Also

* Microsoft Docs - Configuration - https://docs.microsoft.com/en-us/aspnet/core/fundamentals/configuration/?view=aspnetcore-5.0
* Pluralsight - Building Configurable Applications - https://app.pluralsight.com/library/courses/building-configurable-applications-dot-net-generic-host/table-of-contents