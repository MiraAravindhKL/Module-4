# Classes and Objects in Python: Calculate the Area of a Circle

## 🎯 Aim
To write a Python program using a class and object to calculate the area of a circle from the radius entered by the user.

## 🧠 Algorithm
1. Import the `math` module to use the value of pi.
2. Define a class named `cse`.
3. Inside the class, define a method named `mech` that accepts the radius.
4. Calculate the area using the formula: `Area = π × radius × radius`.
5. Create an object of the class.
6. Get the radius from the user, call the method, and display the area.

## 🧾 Program
```python
import math

class cse:
    def mech(self, radius):
        area = math.pi * radius * radius
        return area

obj = cse()

radius = float(input("Enter the radius of the circle: "))
area = obj.mech(radius)

print("Area of the circle:", round(area, 2))
```

## Output
```text
Enter the radius of the circle: 5
Area of the circle: 78.54
```

## Result
Thus, the Python program to calculate the area of a circle using a class, object, and method was executed successfully.
