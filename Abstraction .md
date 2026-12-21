# 🐍 Python OOP: Abstract Class & Method Example

## 🎯 AIM

To create an **abstract class** named `Shape` with an **abstract method** `calculate_area`, and implement this method in two subclasses: `Rectangle` and `Circle`.

---

## 🧠 ALGORITHM

1. **Import ABC module**:
   - Use `from abc import ABC, abstractmethod` to define abstract classes and methods.

2. **Create Abstract Class `Shape`**:
   - Define an abstract method `calculate_area()` with `@abstractmethod`.

3. **Create Subclass `Rectangle`**:
   - Set default values for `length` and `breadth`.
   - Override `calculate_area()` to compute the rectangle area.

4. **Create Subclass `Circle`**:
   - Set default value for `radius`.
   - Override `calculate_area()` to compute the circle area.

5. **Create Objects & Call Methods**:
   - Instantiate `Rectangle` and `Circle`.
   - Call their `calculate_area()` methods.

---

## 
💻 Program
~~~
from abc import ABC, abstractmethod
import math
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
        return math.pi * self.radius ** 2
rect = Rectangle()
circ = Circle()
print("Area of Rectangle:", rect.calculate_area())
print("Area of Circle:", circ.calculate_area())
~~~
## Output
<img width="646" height="71" alt="750342459-05992879-e9dc-4420-a3d5-ff8e0b5ac4ba" src="https://github.com/user-attachments/assets/67825bc7-73f0-475b-baa8-5121e5f1601e" />

## Result
Successfully wrote To create an abstract class named Shape with an abstract method calculate_area, and implement this method in two subclasses: Rectangle and Circle.
