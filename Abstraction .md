# 🐍 Python OOP: Abstract Class & Method Example


AIM:
To create an abstract class named Shape with an abstract method calculate_area() and implement it in two subclasses, Rectangle and Circle.

ALGORITHM:
1. Import ABC and abstractmethod from the abc module.
2. Create an abstract class named Shape.
3. Define an abstract method calculate_area().
4. Create Rectangle and Circle subclasses.
5. Implement the calculate_area() method in both subclasses.
6. Create objects and display the calculated areas.

PROGRAM:
```
from abc import ABC, abstractmethod

class Shape(ABC):
    @abstractmethod
    def calculate_area(self):
        pass

class Rectangle(Shape):
    def __init__(self, length=10, breadth=5):
        self.length = length
        self.breadth = breadth

    def calculate_area(self):
        return self.length * self.breadth

class Circle(Shape):
    def __init__(self, radius=7):
        self.radius = radius

    def calculate_area(self):
        return 3.14 * self.radius * self.radius

r = Rectangle()
c = Circle()

print("Area of Rectangle:", r.calculate_area())
print("Area of Circle:", c.calculate_area())

OUTPUT:
Area of Rectangle: 50
Area of Circle: 153.86

RESULT:
Thus, the Python program to create an abstract class Shape and implement the calculate_area() method in Rectangle and Circle subclasses was executed successfully.
