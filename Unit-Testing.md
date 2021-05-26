# Overview

Unit testing can be a very important tool in longevity and complexity of an application.
Verifying that code behaves as planned is a very important part of programming but testing your entire application whenever you make a change can be very taxing and error prone without an automated testing system.

Unit Testing is more than just "testing" your application's code.
It is a way of organizing your code that will allow it to be testable by breaking your logic down into discrete units of code.

Visual Studio makes it easy to write, track, run, and debug tests.
It has a window called the Test Explorer that lists all found tests in the solution.
It allows you to one, many, or all tests and it will track the last result of each test.

There are several Unit Testing frameworks compatible with Visual Studio. 
The default framework is MSTest.
To add unit tests to a solution, add a MSTest Test Project and any tests in the MSTest project will show in the Test Explorer.

# Basics

## Creating a Test

In order for test methods to be found and run each class and method must be marked with `TestClass` and `TestMethod` Attributes.

```csharp

[TestClass]
public class TestGroup {
  [TestMethod]
  public void Test1 () {
  }
  [TestMethod]
  public void Test2 () {
  }
}

```

## Asserting Test Results



# Advanced



## See Also
 
* Microsoft Docs - Unit Test Basics - https://docs.microsoft.com/en-us/visualstudio/test/unit-test-basics?view=vs-2019
* Microsoft Docs - Unit Test Tutorial - https://docs.microsoft.com/en-us/visualstudio/test/walkthrough-creating-and-running-unit-tests-for-managed-code?view=vs-2019
* Pluralsight Course - Implementing C# Unit Testing - https://app.pluralsight.com/library/courses/basic-unit-testing-csharp-developers/table-of-contents