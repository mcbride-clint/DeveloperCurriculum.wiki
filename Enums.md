Enumeration types in C# can be a very useful tool in making your code more readable and maintainable.
Enums create named integer constants.
This allow you to group associated constants into a reusable object that can add additional context to your code.

```csharp

// enums that do not have set integer values underneath
public enum LocationType 
{
  House,
  Apartment,
  Business
}
// Note: in the background integer values are assigned automatically (0, 1, 2)

// enums with an underlying value that can be used for comparisons
public enum PositionLevel
{
  Associate = 1,
  Senior = 2,
  Manager = 3
}

```

Enums can be used in place of normal integers when passing as a parameter.

```csharp

// Using integer codes
var employee = new Employee(2);

// Using the enums makes the code rely less on "magic" numbers to work and readable
var employee = new Employee(PositionLevel.Senior);

```

# Non-Integer Enums

Once a developer begins using enums, it can quickly become apparent that they need some additional functionality such as a code for an enum so they can have a description/code pair.

They may try incorrectly:

```csharp

public enum Status
{
  AwaitingShipment = "A",
  Shipped = "S",
  Received = "R"  
}

```


## Repo Programming Examples:
* [2-C#-Basics](../tree/main/src/2-C%23-Basics/StandardLibrary/PaCounty.cs) `PaCounty`

## See Also
* Microsoft Docs - Enumeration Types - https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/enum
* Pluralsight - C# Enum Manipulation Guide - https://app.pluralsight.com/guides/enum-manipulation