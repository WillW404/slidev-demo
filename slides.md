---
theme: seriph
title: Python OOP
transition: slide-left
layout: cover
---

# Python GenAI Training Program

## Python OOP

---

## Outline

- Classes
- OOP
- Inheritance
- Multiple Inheritance
- Method Resolution Order
- Mixins
- Polymorphism
- Abstraction
- Encapsulation
- Modules and Packages

---

## Classes

Classes are a way of grouping related data and functions together. Classes are defined using the `class` keyword. Classes can have attributes and methods.

```python
class Person:
    def __init__(self, name, age): # Constructor sets the initial state
        self.name = name           # Create an attribute called name
        self.age = age

    def walking(self):
        print(f'{self.name} is walking')

    def talking(self):
        print(f'{self.name} is talking')

    def eating(self):
        print(f'{self.name} is eating')
```

---

## Class vs Object

A class is a blueprint for creating objects. An object is an instance of a class.

For the person class, we can create multiple objects / instances. An object could represent a person with properties like a name, age, and address and behaviors such as walking, talking, breathing, and running.

---

## Classes - Person Example

```python
class Person:
    def __init__(self, name, age): # Constructor sets the initial state
        self.name = name           # Create an attribute called name
        self.age = age

    def walking(self):
        print(f'{self.name} is walking')

    def __str__(self):
        return f'{self.name} is {self.age} years old'
```

```python
p = Person('John', 30)
p.walking() # John is walking
print(p)    # John is 30 years old
```

---

## OOP

Object-oriented programming (OOP) is a method of structuring a program by bundling related properties and behaviors into individual objects. OOP principles are:

- Inheritance
- Polymorphism
- Abstraction
- Encapsulation

---

## OOP - Inheritance

- Is the ability to derive something specific from something generic.
- Aids in the reuse of code.
- A class can inherit the features of another class and add its own modification.
- The subclass inherits all the properties and methods of the superclass.

---

## OOP - Inheritance

The parent class is the superclass and the child class is known as the subclass.

You inherit from a parent class by creating a new class and putting the name of the parent class into parentheses:

```python
class Parent:
    hair_color = "brown"

class Child(Parent):
    hair_color = "black"

print(Child().hair_color) # "black"
```

---

## OOP - Inheritance

You will also inherit attributes and methods from the parent class:

```python
class Parent:
    speaks = ["English"]

    def walk(self):
        print("Walking")

class Child(Parent):
    def __init__(self):
        super().__init__()
        self.speaks.append("German")

print(Child().speaks) # ["English", "German"]
print(Child().walk()) # "Walking"
```

---

## OOP - Inheritance

Compare parent and child classes:

```python
...
isinstance(Child(), Parent) # True
issubclass(Child, Parent)   # True

isinstance(Parent(), Child) # False
```

---

## Five Types of Inheritance

- Single inheritance
- Multiple inheritance
- Multilevel inheritance
- Hierarchical inheritance
- Hybrid inheritance

---
layout: two-cols-header
---

## Single Inheritance

A subclass inherits from a single superclass.

::right::

```mermaid
flowchart BT
    SubClass["Sub Class"] --> SuperClass["Super Class"]
```

---
layout: two-cols-header
---

## Multiple Inheritance

A subclass inherits from multiple superclasses.

::right::

```mermaid
flowchart BT
    SubClass["Sub Class"] --> SC1["Super Class 1"]
    SubClass --> SC2["Super Class 2"]
```

---
layout: two-cols-header
---

## Multilevel Inheritance

A subclass inherits from a superclass, which in turn inherits from another superclass.

::right::

```mermaid
flowchart BT
    SC2["Sub Class 2"] --> SC1["Sub Class 1"]
    SC1 --> SuperClass["Super Class"]
```

---
layout: two-cols-header
---

## Hierarchical Inheritance

Multiple subclasses inherit from a single superclass.

::right::

```mermaid
flowchart BT
    SC1["Sub Class 1"] --> SuperClass["Super Class"]
    SC2["Sub Class 2"] --> SuperClass
    SC3["Sub Class 3"] --> SuperClass
```

---
layout: two-cols-header
---

## Hybrid Inheritance

Combination of multiple inheritance and multilevel inheritance.

::right::

```mermaid
flowchart BT
    SC3["Sub Class 3"] --> SC1["Sub Class 1"]
    SC3 --> SC2["Sub Class 2"]
    SC1 --> SuperClass["Super Class"]
    SC2 --> SuperClass
```

---

## Multiple Inheritance - Diamond Problem

An ambiguity that can arise as a consequence of allowing multiple inheritance in some object-oriented languages (like C++).

The Diamond problem doesn't exist in Python because it gives preference to the class that gets inherited first.

```python
class Parent_A:
    def name(self):
        print("A")

class Parent_B:
    def name(self):
        print("B")

# Parent_A is inherited first, and will take priority
class Child(Parent_A, Parent_B):
    pass

Child().name() # "A"
```

---

## Method Resolution Order - MRO

MRO is a concept used in inheritance. It is the order in which a method is searched for in a class hierarchy and is especially useful in Python because Python supports multiple inheritance.

In Python, the MRO is from bottom to top and left to right:

1. The method is searched in the class of the object.

2. If not found, it's searched in the immediate superclass, then left to right in the order declared.

```python
Child.mro()
# [<class '__main__.Child'>, <class '__main__.Parent_A'>,
# <class '__main__.Parent_B'>, <class 'object'>]
```

---
layout: two-cols-header
---

## Method Resolution Order

- MRO becomes: D -> C -> A -> B

- It follows C3 Linearization.

::left::

```python
class A:
    def method(self):
        print("A.method() called")

class B:
    def method(self):
        print("B.method() called")

class C(A, B):
    pass

class D(C, B):
    pass
```

::right::

```mermaid
flowchart BT
    D --> C
    D --> B
    C --> A
    C --> B
```

---

## Mixins

A mixin is a class that provides a specific set of behaviors or functionality that can be easily incorporated into other classes.

Unlike traditional inheritance, where the base class defines the structure and behavior of the derived classes, mixins focus on providing additional features that can be combined with multiple classes.

---

## Mixins

Birds can fly, but dogs can't. We can create a mixin that adds the fly method to a class. We can then add the mixin to the Bird class. Both the Bird and Dog classes inherit from the Animal class.

```python
class FlyMixin():
    def fly(self):
        print("Flying")

class Animal():
    pass

class Dog(Animal):
    pass

class Bird(Animal, FlyMixin):
    pass
```

---

## Mixins vs Multiple Inheritance

Multiple inheritance allows a class to inherit from multiple base classes, inheriting both their attributes and methods.

Mixins are classes that provide a specific set of behaviors or functionality that can be easily incorporated into other classes.

The key difference lies in the intention behind their use. Multiple inheritance is useful when you want to create a new class that combines the features of several existing classes. Mixins are typically small, reusable components that can be combined with multiple classes, offering flexibility and avoiding the issues that can arise from deep inheritance hierarchies.

---

## Polymorphism

Polymorphism simply means 'many forms'. In Python this means that you can have one function or object that can be used in different ways.

1. Polymorphism in addition operator

```python
1 + 2             # 3
"Hello" + "World" # "HelloWorld"
```
We know that the `+` operator is used extensively in Python programs. But, it does not have a single usage: we can use it to add numbers, but we can also use it to concatenate strings.

---

## Polymorphism

2. Function Polymorphism

```python
print(len("Programiz"))                          # String
print(len(["Python", "Java", "C"]))              # List
print(len({"Name": "John", "Address": "Nepal"})) # Dictionary
```
`len()` is a built-in Python function that returns the length of an object. It can be used with many different types of objects, including strings, lists, tuples, and dictionaries.

---

## Polymorphism

3. Class Polymorphism

```python
class Cat:
    def sound(self):
        print("Meow")

class Dog:
    def sound(self):
        print("Bark")

for animal in (Cat(), Dog()):
    animal.sound()
```

Notice that we have not created a common superclass or linked the classes together in any way. We just create two classes with a common method name and iterate through it using a common animal variable. It is possible due to polymorphism.


---

## Polymorphism

4. Method Overloading

```python
class Math:
    def add(self, *args):
        if len(args) == 2:
            return args[0] + args[1]
        elif len(args) == 3:
            return args[0] + args[1] + args[2]

m = Math()
print(m.add(1, 2))    # 3
print(m.add(1, 2, 3)) # 6
```

Method overloading is the ability to define the same method multiple times but with different arguments and return type. So Python does not support method overloading. But we can define default values for arguments, `*args`, and `**kwargs` to achieve method overloading.


---

## Polymorphism

5. Method Overriding

```python
class Animal:
    def sound(self):
        print("Animal sound")

class Cat(Animal):
    def sound(self):
        print("Meow")

Cat().sound() # "Meow"
```

Method overriding is the ability to change the implementation of a method in a subclass. In Python, we can override methods by simply defining a method with the same name in the subclass.

---

## Abstraction

Abstraction allows a programmer to hide all the irrelevant data/process of an application in order to reduce complexity and increase the efficiency of the program.

In Python, we can achieve data abstraction by using abstract classes and abstract classes can be created using abc (abstract base class) module and abstractmethod of abc module.

In Python, abstract method feature is not a default feature as in Java. To create abstract methods and abstract classes we have to import the `ABC` and `abstractmethod` classes from abc (Abstract Base Class) library.

---

## Abstraction

An abstract class is a class in which one or more abstract methods are defined. A method that is declared inside the class without its implementation is known as an abstract method.

An abstract method is a method that is declared inside the abstract class but it does not have any implementation. An abstract method of a base class forces its child class to write the implementation of all abstract methods defined in the base class.

```python
from abc import ABC, abstractmethod

class Animal(ABC):
    @abstractmethod
    def sound(self):
        pass
```

---

## Abstraction

Concrete Method: Concrete methods are the methods defined in an abstract base class with their complete implementation. Concrete methods are required to avoid replication of code in subclasses, though they can be overridden in the subclass.

```python
from abc import ABC, abstractmethod

class Animal(ABC):
    @abstractmethod
    def sound(self):
        pass

    def eat(self):
        print("Eating")
```

---

## Encapsulation

Encapsulation is the process of wrapping up variables and methods into a single entity. It hides the implementation details from the user. It is also known as data hiding.

Benefits of encapsulation:

- Security: Encapsulation protects an object from unauthorized access. It allows private and protected access levels to prevent accidental data modification.
- Data hiding: Encapsulation hides the data from the outside world and prevents the data from being modified by accident.

However, Python does not have access modifiers like private, protected, and public. Instead, it uses naming conventions to achieve encapsulation, which is a weak form of encapsulation.

---

## Encapsulation - Naming Convention

| Convention                             | Example   | Meaning                                                           |
| -------------------------------------- | --------- | ----------------------------------------------------------------- |
| Single Leading Underscore              | `_var`    | Indicates that the name is meant for internal use only            |
| Single Trailing Underscore             | `class_`  | Used by convention to avoid naming conflicts with Python keywords |
| Double Leading Underscore              | `__var`   | Triggers name mangling when used in a class context               |
| Double Leading and Trailing Underscore | `__var__` | Indicates special methods defined by Python                       |

---

## Encapsulation

```python
class Person:
    def __init__(self, name, age):
        self.name = name
        self._age = age
        self.__address = "Nepal"

class Student(Person):
    def __init__(self, name, age):
        super().__init__(name, age)
    def get_age(self):
        return self._age

s = Student("Peter", 20)
print(s.name)      # "Peter"
print(s._age)      # 20, but should not be accessed directly
print(s.get_age()) # 20
```

---

## Encapsulation - Name Mangling

Name mangling happens when the methods in a class are compiled. Attribute names like `__foo` are turned into `_ClassName__foo`, where ClassName is the name of the class the method is defined in. Note that you can use name mangling for attributes of other objects!

```python
# AttributeError: 'Student' object has no attribute '__address'
print(s.__address)

print(s._Person__address) # "Nepal"
```

---
layout: two-cols-header
---

## Modules

A module is a file containing Python definitions and statements. The file name is the module name with the suffix `.py` appended. Within a module, the module's name (as a string) is available as the value of the global variable `__name__`.

There are three types of modules in Python:

- Built-in modules: like `math`, `random`, `sys`, etc.
- Written in Python: like `datetime`, `calendar`, etc.
- Written in C and integrated with Python: like `re`, `sqlite3`, etc.

::left::

```python
s = "Hello World"
a = [1, 2, 3, 4]

def foo():
    print("foo")

class Foo:
    pass
```

::right::

```python
import my_module

print(my_module.s) # "Hello World"
print(my_module.a) # [1, 2, 3, 4]
my_module.foo()    # "foo"
f = my_module.Foo()
```

<style>
    .two-cols-header {
        column-gap: 1rem;
    }
</style>

---

## Modules - Search Path

When you import a module, Python searches for the module in the following order:

1. The current directory: Python first searches for the module in the current directory from where the program is run.
2. `PYTHONPATH` environment variable: If the module is not found in the current directory, Python searches each directory in the `PYTHONPATH` variable.
3. The installation-dependent default directory: If the module is not found in the above two places, Python checks the default directory.

---

## Modules - `__name__`

Any .py file that contains a module is essentially also a Python script, and there isn't any reason it can't be executed like one.

However, there is a value in being able to distinguish between when a file is used as a script, and when it is being used as a module. For this reason, Python has a special variable called `__name__`.

When a Python file is executed, its `__name__` is set to `__main__`. When a Python file is imported as a module, its `__name__` is set to the name of the file.

Therefore, it is common to have the following code at the end of a module:

```python
if __name__ == "__main__":
    # execute only if run as a script
    main()
```

---

## Packages

Packages are a way of structuring Python's module namespace by using "dotted module names". For example, the module name `A.B` designates a submodule named `B` in a package named `A`.

```python
import A.B
```
Each package in Python is a directory which MUST contain a special file called `__init__.py`. This file can be empty, and it indicates that the directory it contains is a Python package, so it can be imported the same way a module can be imported.


---

## Packages and Modules - import

`import` is used to import modules and packages in Python. `from` is used to import specific attributes or functions from a module or package.

```python
from <module_name> import <name(s)>
```

Examples:

```python
import A.B
from A.B import foo
```

`foo` is a function defined in the module `B` in the package `A`. And now we can use `foo` directly without using the `A.B` prefix.

---
layout: center
---

## QUESTIONS?
