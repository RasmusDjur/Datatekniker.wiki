## Namespace
* A namespace is used to organize code and prevent naming conflicts.
* It acts like a "folder" for classes and methods.
___
## Class
* A class is a blueprint for creating objects.
* It defines what properties (variables) and methods (functions) an object can have.
* Example:
___
## static
* static means the method or variable belongs to the class itself, not an object of the class.
___
## void
* The method does not return a value.
* When to Use void: You would typically use void when the method's purpose is to perform an action, rather than to compute and return a value. This is common for methods that modify the state of an object, print output, or interact with external systems, but don't need to return anything to the caller.
* When Not to Use void: You should not use void if the method needs to return data to the calling code. In this case, the method should return a specific type, such as int, string, bool, etc., depending on what data you want to send back.
___
## Main
* It is the first method that runs when the program starts.
```
namespace MinApplikation 
{
    class Program 
    {
        static void Main(string[] args)
        {
            Console.WriteLine("Hej verden!");
        }
    }
}
```
___
## public
* public means the method or variable can be accessed from anywhere.
* Example:
```
public class Person {
    public string Name; // Can be accessed from outside the class
}
```
___
## private
* private means the method or variable can only be accessed within the same class.
* Example:
```
class Person 
{
    private int age; // Cannot be accessed from outside the class

    private void SetAge(int newAge) 
    {
        age = newAge;
    }
}
```
___
## internal
* internal means that a class or method can only be accessed within the same assembly (same project in Visual Studio).
* Example:
```
internal class MyClass 
{
    internal void MyMethod() 
    {
        Console.WriteLine("Only accessible within the same project.");
    }
}
```
___
## protected
* protected means the method or variable can be accessed within the same class and in derived (child) classes.
* Example:
```
class Animal 
{
    protected void MakeSound() 
    {
        Console.WriteLine("Animal sound");
    }
}

class Dog : Animal 
{
    public void Bark() 
    {
        MakeSound(); // Can access the protected method
        Console.WriteLine("Bark!");
    }
}
```
___
## abstract
* abstract is used in an abstract class, which cannot be instantiated.
* An abstract method must be overridden in derived classes.
* Example:
```
abstract class Animal 
{
    public abstract void MakeSound(); // Must be implemented in a subclass
}

class Dog : Animal 
{
    public override void MakeSound() 
    {
        Console.WriteLine("Bark!");
    }
}
```
___
## override
* The override keyword is used to replace a method from an inherited class (a parent class).
* This is part of polymorphism, one of the key concepts of OOP.
* Example:
```
class Animal 
{
    public virtual void MakeSound() 
    {
        Console.WriteLine("Some generic sound");
    }
}

class Dog : Animal 
{
    public override void MakeSound() 
    {
        Console.WriteLine("Bark!");
    }
}
```
___
## new
* new is used to create an instance (object) of a class.
* Example:
```
class Person 
{
    public string Name;
}

Person p = new Person(); // Creating a new object
p.Name = "John";
```
___
## this
* this refers to the current instance of the class.
* It is often used to avoid naming conflicts.
* Example:
```
class Person 
{
    private string name;

    public void SetName(string name) 
    {
        this.name = name; // "this.name" refers to the class variable
    }
}
```
___
## const
* const is used for variables that cannot change after being assigned.
* Example:
```
class MathConstants 
{
    public const double Pi = 3.14159; // Cannot change this value
}
```
___
## Constructor
* A constructor is a special method used to initialize objects. It is automatically called when an object of a class is created.

### Features of Constructors in C#:
* Same Name as the Class – The constructor must have the same name as the class.
* No Return Type – A constructor does not return any value, not even void.
* Can be Overloaded – You can have multiple constructors with different parameters (constructor overloading).
* Called Automatically – When you create an instance of a class, the constructor is called to initialize the object.
* Example:
```
class Car
{
    public string Brand;

    // Constructor
    public Car(string brand)
    {
        Brand = brand;
    }

    public void Show()
    {
        Console.WriteLine("Brand: " + Brand);
    }
}
```
___
## try, catch, and throw
The try, catch, and throw keywords are used together to handle and raise exceptions in C#. An exception is an error that occurs during the execution of the program.

* try block contains the code that might throw an exception.
* catch block defines how to handle the exception if it occurs.
* throw keyword is used to explicitly raise an exception. It allows you to signal that something has gone wrong, either by creating a new exception or by re-throwing an existing one.

* Just like the override keyword allows a derived class to replace a method from a parent class, try and catch allow us to handle errors in a specific way, preventing them from disrupting the entire program flow.

### When to Use throw:
* Throwing an Exception: You can use throw to raise an exception when something goes wrong. This is commonly used for input validation or when some business rule fails.
* Re-throwing an Exception: You can also use throw to re-throw an exception after catching it, to allow further handling by higher levels of your program.

* Example

```
using System;

class Program
{
    static void Main()
    {
        try
        {
            // Code that may throw an exception
            int number = int.Parse("abc");  // This will throw a FormatException
        }
        catch (FormatException ex)
        {
            // Handle the exception specifically
            Console.WriteLine("Error: " + ex.Message);
        }
        catch (Exception ex)
        {
            // Handle any other general exceptions
            Console.WriteLine("General error: " + ex.Message);
        }
        
        try
        {
            // Example of throwing an exception manually
            ValidateAge(-1);  // This will throw a custom exception
        }
        catch (ArgumentOutOfRangeException ex)
        {
            Console.WriteLine("Caught exception: " + ex.Message);  // Handle the thrown exception
        }
    }

    static void ValidateAge(int age)
    {
        if (age < 0)
        {
            // Throw an exception when the age is invalid
            throw new ArgumentOutOfRangeException("age", "Age cannot be negative.");
        }
        else
        {
            Console.WriteLine("Age is valid.");
        }
    }
}
```
___
## Array
* An array in C# is a fixed-size collection that can hold multiple elements of the same type. Arrays allow you to store and access data using an index. The index is zero-based, meaning the first element in the array is accessed with index 0
## Key Characteristics of Arrays:
* Fixed Size: Once an array is created, its size cannot be changed. The size is set when you create the array.
* Same Data Type: All elements in an array must be of the same type (e.g., int[], string[]).
* Zero-based Indexing: The first element of the array is at index 0, the second at index 1, and so on.
* Efficient Memory Usage: Arrays are a more memory-efficient way to store data compared to other collection types because their size is fixed and they don't require resizing.
* Example:
```
class Program
{
    static void Main()
    {
        // Declaring and initializing an array of integers
        int[] numbers = { 1, 2, 3, 4, 5 }; // Array with 5 elements

        // Accessing array elements by index
        Console.WriteLine(numbers[0]);  // Outputs: 1 (First element)
        Console.WriteLine(numbers[4]);  // Outputs: 5 (Last element)

        // Changing an element in the array
        numbers[2] = 10;
        Console.WriteLine(numbers[2]);  // Outputs: 10
    }
}
```
___
## List<T>
* In C#, List<T> is a generic collection class provided by the .NET framework that allows you to store a collection of elements of the same type. It is part of the System.Collections.Generic namespace. Unlike arrays, List<T> is dynamic, meaning it can grow or shrink in size as elements are added or removed. It also provides methods for easy access, modification, and manipulation of elements in the list.
* Example
```
        // Create a List of integers
        List<int> numbers = new List<int>();
```
### Key Features:
* Dynamic Size: The size of the list can change automatically as you add or remove elements.
* Type Safety: Since it's a generic collection, List<T> ensures that only elements of the specified type T can be added.
* Indexing: You can access elements in a list using an index (like an array).
* Provides Useful Methods: Methods like Add(), Remove(), Insert(), Contains(), and more, make it easy to work with collections of data.

### Key Methods and Properties for List<T>:
* Add(): Adds an element to the end of the list.
```
myList.Add(5);
```
* Insert(): Inserts an element at a specific index in the list.
```
myList.Insert(1, 10);  // Inserts 10 at index 1
```
* Remove(): Removes the first occurrence of a specific element.
```
myList.Remove(5);  // Removes the first occurrence of 5
```
* RemoveAt(): Removes the element at a specified index.
```
myList.RemoveAt(2);  // Removes the element at index 2
```
* Contains(): Checks if the list contains a specific element.
```
bool containsValue = myList.Contains(10);
```
* Count: Gets the number of elements in the list.
```
int numberOfElements = myList.Count;
```
Clear(): Removes all elements from the list.
```
myList.Clear();
```
* IndexOf(): Returns the index of the first occurrence of a specified element.
```
int index = myList.IndexOf(10);  // Returns the index of 10
```
* Sort(): Sorts the elements of the list.
```
myList.Sort();
```
* Reverse(): Reverses the order of the elements in the list.
```
myList.Reverse();
```
___
## Stack
* A stack is a collection that follows the LIFO (Last In, First Out) principle. This means that the last item added to the stack is the first one to be removed. Think of it like a stack of plates—when you add a new plate, it goes on top, and when you take one off, you remove the top plate first.
___
## Dictionary
* A Dictionary in C# is a collection that stores key-value pairs. Each key is unique and maps to a specific value, allowing for fast lookups, additions, and deletions. Dictionaries are useful when you need to quickly retrieve values based on a unique identifier.
```
class Program
{
    static void Main()
    {
        Dictionary<string, int> ages = new Dictionary<string, int>
        {
            { "Alice", 25 }, { "Bob", 30 }
        };

        Console.WriteLine(ages["Alice"]); // Outputs: 25
    }
}
```
___