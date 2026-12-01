
# Abstraction in Python

## 1. What is Abstraction?

### Definition (Interview)
Abstraction is an OOP concept that hides internal implementation details and exposes only the essential features of an object to the user.

It focuses on **what an object does rather than how it does it.**

### Hinglish Explanation
Abstraction ka simple meaning hai unnecessary implementation details ko hide karna aur user ko sirf necessary functionality show karna.

**Real-world Example: ATM**

Jab hum ATM use karte hain:
- PIN enter karte hain.
- Amount enter karte hain.
- Cash withdraw karte hain.

Lekin hume nahi pata hota ki internally:
- ATM bank server se kaise communicate karta hai.
- Account balance kaise verify hota hai.
- Transaction kaise process hota hai.
- Database kaise update hota hai.

Hum sirf required functionality use karte hain, internal implementation hidden rehti hai.

This is called **Abstraction**.

### Key Points
- Hides implementation details.
- Shows only essential functionality.
- Reduces code complexity.
- Improves code maintainability.

---

## 2. How to Achieve Abstraction in Python?

Python mein abstraction achieve karne ke liye primarily use karte hain:

1. Abstract Classes
2. Abstract Methods
3. `abc` Module (Abstract Base Classes)

Python provides the `abc` module to implement abstraction.

### Import Syntax

```python
from abc import ABC, abstractmethod
```

- `ABC`: Base class used to define an abstract class.
- `@abstractmethod`: Decorator used to declare an abstract method.

---

## 3. What is an Abstract Class?

### Definition (Interview)
An abstract class is a class that cannot be instantiated directly while it contains unimplemented abstract methods. It is designed to be inherited by other classes.

It can contain both abstract methods and concrete methods.

### Hinglish Explanation
Abstract class ek blueprint ki tarah hoti hai.

Iska purpose child classes ko ek common structure provide karna hota hai.

For example, different employees ki salary calculate karne ka logic different ho sakta hai, but sabhi employees ke paas `calculate_salary()` method hona chahiye.

Hum parent class mein common structure define karenge aur child classes mein actual implementation provide karenge.

### Example

```python
from abc import ABC, abstractmethod

class Employee(ABC):

    @abstractmethod
    def calculate_salary(self):
        pass


class FullTimeEmployee(Employee):

    def calculate_salary(self):
        return 50000


class PartTimeEmployee(Employee):

    def calculate_salary(self):
        return 20000


emp1 = FullTimeEmployee()
emp2 = PartTimeEmployee()

print(emp1.calculate_salary())
print(emp2.calculate_salary())
```

### Output

```text
50000
20000
```

### Explanation

1. `Employee` inherits from `ABC`, so it becomes an abstract base class.
2. `calculate_salary()` is declared as an abstract method.
3. Child classes must implement this method.
4. `FullTimeEmployee` and `PartTimeEmployee` provide their own implementations.
5. We can create objects of these concrete child classes.

---

## 4. What is an Abstract Method?

### Definition (Interview)
An abstract method is a method declared in an abstract class using the `@abstractmethod` decorator. Concrete subclasses must override it before they can be instantiated.

### Hinglish Explanation
Abstract method ek aisa method hota hai jiska declaration parent class mein hota hai, lekin uski actual implementation child class provide karti hai.

### Example

```python
from abc import ABC, abstractmethod

class Animal(ABC):

    @abstractmethod
    def make_sound(self):
        pass


class Dog(Animal):

    def make_sound(self):
        return "Bark"


class Cat(Animal):

    def make_sound(self):
        return "Meow"


dog = Dog()
cat = Cat()

print(dog.make_sound())
print(cat.make_sound())
```

### Output

```text
Bark
Meow
```

### Explanation
- `make_sound()` is an abstract method.
- `Dog` implements it as `Bark`.
- `Cat` implements it as `Meow`.
- Each child class provides its own implementation.

---

## 5. What Happens if We Create an Object of an Abstract Class?

We cannot instantiate an abstract class if it contains unimplemented abstract methods.

### Example

```python
from abc import ABC, abstractmethod

class Vehicle(ABC):

    @abstractmethod
    def start(self):
        pass


v = Vehicle()
```

### Output

```text
TypeError: Can't instantiate abstract class Vehicle
with abstract method start
```

### Explanation
Vehicle contains an abstract method `start()` that has not been implemented.

Therefore, Python does not allow us to create its object.

---

## 6. What Happens if a Child Class Does Not Implement an Abstract Method?

If a child class does not implement all inherited abstract methods, it also remains abstract.

Therefore, we cannot instantiate that child class.

### Example

```python
from abc import ABC, abstractmethod

class Vehicle(ABC):

    @abstractmethod
    def start(self):
        pass


class Car(Vehicle):
    pass


c = Car()
```

### Output

```text
TypeError: Can't instantiate abstract class Car
with abstract method start
```

### Explanation
- `Car` inherits from `Vehicle`.
- `Car` does not implement `start()`.
- Therefore, `Car` remains abstract.
- We cannot create its object.

**Important:** A concrete child class must implement all inherited abstract methods before its object can be created.

---

## 7. Can an Abstract Class Have Normal Methods?

### Interview Answer
Yes, an abstract class can contain both abstract methods and concrete (normal) methods. Concrete methods can be directly inherited and used by child classes.

### Example

```python
from abc import ABC, abstractmethod

class Bank(ABC):

    @abstractmethod
    def calculate_interest(self):
        pass

    def bank_details(self):
        return "Welcome to ABC Bank"


class SBI(Bank):

    def calculate_interest(self):
        return 7


obj = SBI()

print(obj.calculate_interest())
print(obj.bank_details())
```

### Output

```text
7
Welcome to ABC Bank
```

### Explanation
- `calculate_interest()` is an abstract method.
- `bank_details()` is a concrete method.
- Child class must implement `calculate_interest()`.
- Child class can directly inherit and use `bank_details()`.

---

## 8. Can an Abstract Class Have a Constructor?

### Interview Answer
Yes, an abstract class can have a constructor using `__init__()`. Child classes can use the parent constructor through inheritance and `super()`.

### Example

```python
from abc import ABC, abstractmethod

class Employee(ABC):

    def __init__(self, name):
        self.name = name

    @abstractmethod
    def work(self):
        pass


class Developer(Employee):

    def work(self):
        return f"{self.name} writes code"


obj = Developer("Soni")

print(obj.work())
```

### Output

```text
Soni writes code
```

### Explanation
The abstract class initializes the employee name using its constructor, while the child class implements the abstract `work()` method.

---

## 9. Can an Abstract Class Have Multiple Abstract Methods?

Yes, an abstract class can contain multiple abstract methods.

A concrete child class must implement all inherited abstract methods.

### Example

```python
from abc import ABC, abstractmethod

class Vehicle(ABC):

    @abstractmethod
    def start(self):
        pass

    @abstractmethod
    def stop(self):
        pass


class Car(Vehicle):

    def start(self):
        print("Car started")

    def stop(self):
        print("Car stopped")


obj = Car()

obj.start()
obj.stop()
```

### Output

```text
Car started
Car stopped
```

---

## 10. Can an Abstract Method Have an Implementation?

Yes, an abstract method can also contain an implementation in Python.

However, it remains abstract, and a concrete subclass must override it before it can be instantiated.

### Example

```python
from abc import ABC, abstractmethod

class Animal(ABC):

    @abstractmethod
    def sound(self):
        print("Animal makes a sound")


class Dog(Animal):

    def sound(self):
        print("Dog barks")


obj = Dog()
obj.sound()
```

### Output

```text
Dog barks
```

---

## 11. Can an Abstract Class Have Zero Abstract Methods?

Yes, a class can inherit from `ABC` without defining any abstract methods.

Such a class can be instantiated because it has no unimplemented abstract methods.

### Example

```python
from abc import ABC

class Employee(ABC):

    def show(self):
        print("Employee details")


obj = Employee()
obj.show()
```

### Output

```text
Employee details
```

---

## 12. Real-World Example: Payment System

Imagine we are developing a payment application that supports:

- Credit Card Payment
- UPI Payment
- Net Banking Payment

Every payment method has a common functionality called `pay()`, but its internal implementation can be different.

### Example

```python
from abc import ABC, abstractmethod

class Payment(ABC):

    @abstractmethod
    def pay(self, amount):
        pass


class CreditCard(Payment):

    def pay(self, amount):
        print(f"Paid {amount} using Credit Card")


class UPI(Payment):

    def pay(self, amount):
        print(f"Paid {amount} using UPI")


class NetBanking(Payment):

    def pay(self, amount):
        print(f"Paid {amount} using Net Banking")


p1 = CreditCard()
p2 = UPI()
p3 = NetBanking()

p1.pay(1000)
p2.pay(2000)
p3.pay(3000)
```

### Output

```text
Paid 1000 using Credit Card
Paid 2000 using UPI
Paid 3000 using Net Banking
```

### Where is Abstraction Used?

1. `Payment` is an abstract class.
2. `pay()` is an abstract method.
3. Different payment classes provide their own implementations.
4. The user interacts with the common `pay()` functionality without needing to know the internal processing details.

---

# 13. Abstract Class vs Normal Class

| Abstract Class | Normal Class |
|---|---|
| Cannot be instantiated while abstract methods remain unimplemented. | Can be instantiated. |
| Used as a blueprint for child classes. | Used to create objects. |
| Can contain abstract methods. | Does not require abstract methods. |
| Can contain concrete methods. | Can contain concrete methods. |
| Usually inherited by subclasses. | May or may not be inherited. |

---

# 14. Abstract Class vs Interface

Python does not have a separate `interface` keyword like Java.

However, Python supports interface-like behaviour through Abstract Base Classes (ABCs) and `typing.Protocol`.

| Abstract Class | Interface-like ABC |
|---|---|
| Can contain abstract methods. | Usually focuses on abstract methods. |
| Can contain implemented methods. | Typically focuses on defining required behaviour. |
| Can contain constructors and instance variables. | Usually focuses on method contracts. |
| Can provide shared functionality. | Mainly defines required behaviour. |

**Interview Tip:** Python does not have a separate interface keyword. ABCs can be used to define interface-like contracts.

---

# 15. Abstraction vs Encapsulation

This is one of the most frequently asked OOP interview questions.

| Abstraction | Encapsulation |
|---|---|
| Hides implementation details. | Bundles data and methods together and controls access to data. |
| Focuses on what an object does. | Focuses on how data and behaviour are organized and protected. |
| Achieved using ABCs and abstract methods. | Achieved using classes, properties and access-control conventions. |
| Reduces complexity. | Helps maintain data integrity. |

### Hinglish Explanation

**Abstraction:** ATM use karte time hume sirf withdrawal functionality dikhayi deti hai. Internal processing hidden rehti hai.

**Encapsulation:** Bank account ka balance class ke andar maintain kiya jata hai, aur controlled methods ke through access ya update kiya jata hai.

### Remember
- Abstraction = Hiding implementation details.
- Encapsulation = Bundling data and methods with controlled access.

---

# 16. Abstraction vs Polymorphism

| Abstraction | Polymorphism |
|---|---|
| Hides internal implementation details. | Allows different objects to respond to the same method call differently. |
| Focuses on essential functionality. | Focuses on multiple forms of behaviour. |
| Achieved using abstract classes and methods. | Achieved through method overriding and other polymorphic behaviour. |

---

# 17. Interview Questions and Answers

## Basic Questions

### Q1. What is abstraction in Python?

**Answer:**

Abstraction is an OOP concept that hides internal implementation details and shows only essential functionality to the user. It helps reduce complexity and makes code easier to maintain.

### Q2. How do you achieve abstraction in Python?

**Answer:**

We achieve abstraction in Python using abstract classes and abstract methods provided by the `abc` module.

### Q3. What is an abstract class?

**Answer:**

An abstract class is a class that cannot be instantiated directly while it contains unimplemented abstract methods. It is designed to be inherited by other classes.

### Q4. What is an abstract method?

**Answer:**

An abstract method is a method declared using the `@abstractmethod` decorator. Concrete subclasses must implement it before they can be instantiated.

### Q5. What is the purpose of the ABC module?

**Answer:**

The `abc` module stands for Abstract Base Classes. It provides the `ABC` class and `@abstractmethod` decorator to implement abstraction in Python.

### Q6. Can we create an object of an abstract class?

**Answer:**

No, we cannot instantiate an abstract class while it has unimplemented abstract methods. We need to implement those methods in a concrete subclass first.

### Q7. Can an abstract class have normal methods?

**Answer:**

Yes, an abstract class can contain both abstract methods and concrete methods. Concrete methods can be directly inherited by child classes.

### Q8. Can an abstract class have a constructor?

**Answer:**

Yes, an abstract class can have a constructor using `__init__()`. Child classes can use it through inheritance and `super()`.

### Q9. What happens if a child class does not implement an abstract method?

**Answer:**

The child class also remains abstract, and we cannot create its object until all inherited abstract methods are implemented.

### Q10. Can an abstract class have zero abstract methods?

**Answer:**

Yes, a class can inherit from `ABC` without defining abstract methods. It can still be instantiated because there are no unimplemented abstract methods.

## Intermediate and Tricky Questions

### Q11. Can we have multiple abstract methods in one abstract class?

**Answer:**

Yes, an abstract class can contain multiple abstract methods, and concrete child classes must implement all of them.

### Q12. Can an abstract method have an implementation?

**Answer:**

Yes, an abstract method can have a method body in Python. However, it remains abstract, and concrete subclasses must override it before they can be instantiated.

### Q13. Can we override an abstract method in a child class?

**Answer:**

Yes, abstract methods are designed to be overridden by child classes with their own implementation.

### Q14. What is the difference between ABC and abstractmethod?

**Answer:**

`ABC` is a base class used to define abstract classes, whereas `@abstractmethod` is a decorator used to declare abstract methods inside those classes.

### Q15. Is abstraction possible without inheritance in Python?

**Answer:**

Python also supports structural approaches such as `typing.Protocol`, which allow abstraction-like contracts without requiring explicit inheritance. However, the standard ABC approach generally uses inheritance.

### Q16. What is the difference between abstraction and polymorphism?

**Answer:**

Abstraction hides implementation details and exposes essential functionality, whereas polymorphism allows different objects to respond to the same method call in different ways.

### Q17. What is the real-world benefit of abstraction?

**Answer:**

Abstraction reduces complexity, improves code reusability, provides a common structure, and makes applications easier to maintain and extend.

---

# 18. Practical Coding Interview Questions

## Practice 1: Predict the Output

```python
from abc import ABC, abstractmethod

class Shape(ABC):

    @abstractmethod
    def area(self):
        pass


class Circle(Shape):

    def area(self):
        return 3.14 * 5 * 5


obj = Circle()
print(obj.area())
```

**Output:**

```text
78.5
```

**Explanation:** Circle implements the abstract method `area()`, so its object can be created.

## Practice 2: Will This Code Work?

```python
from abc import ABC, abstractmethod

class Animal(ABC):

    @abstractmethod
    def sound(self):
        pass


class Dog(Animal):
    pass


obj = Dog()
print(obj)
```

**Answer:** No, it will raise a `TypeError`.

**Explanation:** Dog has not implemented the abstract method `sound()`, so it cannot be instantiated.

## Practice 3: Identify Abstract and Concrete Methods

```python
from abc import ABC, abstractmethod

class Database(ABC):

    @abstractmethod
    def connect(self):
        pass

    def close(self):
        print("Connection closed")
```

**Answer:**

- Abstract class: `Database`
- Abstract method: `connect()`
- Concrete method: `close()`

---

# 19. Quick Revision Cheat Sheet

| Concept | Remember |
|---|---|
| Abstraction | Hides implementation details |
| ABC | Abstract Base Class |
| `ABC` | Base class for creating ABCs |
| `@abstractmethod` | Declares an abstract method |
| Abstract class | Cannot instantiate while abstract methods remain |
| Abstract method | Must be implemented by concrete subclasses |
| Concrete method | Normal method with implementation |
| `abc` | Python's abstraction module |

---

# 20. Most Important Questions for Interviews

Focus especially on these five questions:

1. What is abstraction in Python?
2. How is abstraction achieved in Python?
3. What is the difference between an abstract class and an abstract method?
4. Can an abstract class have normal methods and constructors?
5. What is the difference between abstraction and encapsulation?

---

## Final Interview Tip

Remember this simple explanation:

**Abstraction = Hiding implementation details + Showing essential functionality.**

Use the ATM or Payment System example when the interviewer asks you to explain abstraction with a real-world example.
