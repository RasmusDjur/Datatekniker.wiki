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

