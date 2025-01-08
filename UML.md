## What is UML?
[UML], short for Unified Modeling Language, is a standardized modeling language consisting of an integrated set of diagrams, developed to help system and software developers for specifying, visualizing, constructing, and documenting the artifacts of software systems, as well as for business modeling and other non-software systems.

The UML represents a collection of best engineering practices that have proven successful in the modeling of large and complex systems. The UML is a very important part of developing object oriented software and the software development process. The UML uses mostly graphical notations to express the design of software projects. Using the UML helps project teams communicate, explore potential designs, and validate the architectural design of the software.

### Static diagrams
Static diagrams show the structure of the system and its parts on different abstraction and implementation levels and how they are related to each other. The elements in a structure diagram represent the meaningful concepts of a system, and may include abstract, real world and implementation concepts, there are seven types of structure diagram as follows:

* Class Diagram
* Component Diagram
* Deployment Diagram
* Object Diagram
* Package Diagram
* Composite Structure Diagram
* Profile Diagram

### Dynamic diagrams
Dynamic diagrams show the relationships and interactions between different actors or objects. They show the dynamic behaviour of the system and the changes to the system itself. The dynamic diagrams are:

* Use Case Diagram
* Activity Diagram
* State Machine Diagram
* Sequence Diagram
* Communication Diagram
* Interaction Overview Diagram
* Timing Diagram

### Most important diagrams
This might be pretty dependent of your needs and position inside of a company. In my eyes, there are four diagrams, that you will use more than the others. These “more important” ones are:

* Class Diagram
* Object Diagram
* Use Case Diagram
* Activity Diagram

### Class Diagram
The Class Diagram is by far the most used one of these. It consists of different boxes that contain the class name, some attributes and methods if there are any. All these fields can have special annotation like the access configuration. This class diagram should contain the most important things of a good class diagram.

![image](https://github.com/user-attachments/assets/ee9516f7-bd75-487e-b678-f1888638c947)

### Object Diagram
An Object diagram is more or less a class diagram with concrete values in it.

![image](https://github.com/user-attachments/assets/a27d3164-e007-4846-8649-269dafc83128)

### UseCase Diagram
The UseCase diagram is the first dynamic diagram in my list. It shows the different actors of a system and what they can do.

![image](https://github.com/user-attachments/assets/d5229613-1428-4079-a886-9ef3e6eb32c1)

In this example Max and the CI Build System are the actors. The actors always need to be outside the system itself. The blue and purple ovals are the actions that these actors can perform. They are connected with black lines to the corresponding actor. The <<include>> arrow defines a dependency for a thing to happen after another.

Or in code: A function that calls another function in its body.

### Activity Diagram
The activity diagram shows pretty mouch the same stuff as the UseCase diagram, but has also the opportunity to add if statements to its actions. I even think it is a way easier diagram to understand the basics of a system.

![image](https://github.com/user-attachments/assets/8f5020f8-584d-491d-aa91-01c37225c4ae)

This diagram has a start and an endpoint. You can see exactly where the actions get triggered and when what gets executed. In this diagram, you can also see when and why stuff gets executed.

