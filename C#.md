### Namespace
* A namespace is used to organize code and prevent naming conflicts.
* It acts like a "folder" for classes and methods.
### Class
* A class is a blueprint for creating objects.
* It defines what properties (variables) and methods (functions) an object can have.
* Example:
### Static
* static means the method or variable belongs to the class itself, not an object of the class.
### Void
* The method does not return a value.
* When to Use void: You would typically use void when the method's purpose is to perform an action, rather than to compute and return a value. This is common for methods that modify the state of an object, print output, or interact with external systems, but don't need to return anything to the caller.
* When Not to Use void: You should not use void if the method needs to return data to the calling code. In this case, the method should return a specific type, such as int, string, bool, etc., depending on what data you want to send back.
### Main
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
### public
* public means the method or variable can be accessed from anywhere.
* Example:
```
public class Person {
    public string Name; // Can be accessed from outside the class
}
```

### private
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

### internal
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
### protected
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
### abstract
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

### override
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
### new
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

### this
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
### const
* const is used for variables that cannot change after being assigned.
* Example:
```
class MathConstants 
{
    public const double Pi = 3.14159; // Cannot change this value
}
```

### Constructor
* A constructor is a special method used to initialize objects. It is automatically called when an object of a class is created.

Features of Constructors in C#:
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

### The try and catch Keywords:
* The try and catch keywords are used to handle exceptions in C#. An exception is an error that occurs during the execution of the program. The try block contains code that might throw an exception, and the catch block defines how to handle it. This mechanism ensures that a program can continue running even if an error occurs.

* Just like the override keyword allows a derived class to replace a method from a parent class, try and catch allow us to handle errors in a specific way, preventing them from disrupting the entire program flow.
* Example

```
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
    }
}
```