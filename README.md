# Python-program-to-find-the-area-of-a-triangle-whose-sides-are-given

import math

a = float(input("Enter the length of side a: "))
b = float(input("Enter the length of side b: "))
c = float(input("Enter the length of side c: "))

if a + b > c and a + c > b and b + c > a:
    s = (a + b + c) / 2
    area = math.sqrt(s * (s - a) * (s - b) * (s - c))
    print("Area of the triangle is:", area)
else:
    print("The given sides do not form a valid triangle.")

OUTPUT:

Enter the length of side a: 5
Enter the length of side b: 8
Enter the length of side c: 6
Area of the triangle is: 14.981238266578634


