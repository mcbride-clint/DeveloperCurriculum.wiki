# Overview 

Objects are the lowest level building blocks of .Net. 
Everything inherits from the `Object` base Type. 
A Class is a definition of a type and it's behaviors.
Classes are always passed by reference between functions and an instance of the class is `null` until it is initialized.

* Note: Structs are another type of Object that are passed by value.

A class is meant to encapsulate a single idea/concept such as a business process or business object.
It will encapsulate fields, properties, and methods that will accomplish that concept.

```CSharp

public class User { // basic definition of a class. By default it has not additional functionality over Object
  // Fields, properties, and methods go here...
} 

...

User user; // null instance of user
user = new User(); // initializes user with a new instance of User

```

# Constructor

## See Also
* .Net Common Type System - https://docs.microsoft.com/en-us/dotnet/standard/base-types/common-type-system
* Classes C# Programming Guide - https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/classes