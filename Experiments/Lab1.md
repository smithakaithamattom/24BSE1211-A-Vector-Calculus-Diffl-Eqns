
# EXPERIMENT 1
# Introducing Different Libraries of Python

## 1. Print – Hello Good Morning!

The classic first program for any language.

```python
print("Hello Good morning!")
```

## 2. Variables and Data Types

Introduction to different data types like integers, floats and strings.

```python
x = 8              # integer
y = 4.5            # float
name = "Python"    # string
is_student = True  # boolean

print(x, y, name, is_student)
type(x)
type(y)
```

## 3. Loops

Using for and while loops.

```python
# for loop
for i in range(5):
    print("for loop iteration:", i)

# while loop
n = 0
while n < 3:
    print("while loop iteration:", n)
    n += 1
```

## 4. Functions

Defining and calling Functions.

```python
def add_numbers(a, b):
    return a + b

result = add_numbers(3, 4)
print("sum:", result)
```

## 5. Basic Numerical Computations Using NumPy

NumPy is useful for numerical operations.

```python
import numpy as np

# Solve 2x + 3y = 5, 4x + 4y = 6

A = np.array([[2, 3], [4, 4]])  # creates a NumPy array (matrix)
B = np.array([5, 6])

X = np.linalg.solve(A, B)

print("solution X=", X)
```

## 6. Plotting Graphs with Matplotlib

Matplotlib is used for simple visualizations.

### Plotting a Sine Wave

```python
import matplotlib.pyplot as plt
import numpy as np

x = np.linspace(0, 50, 100)
y = np.sin(x)

plt.plot(x, y)
plt.xlabel("x")
plt.ylabel("sin(x)")
plt.title("sin wave")
plt.show()
```

### Plotting an Exponential Curve

```python
import matplotlib.pyplot as plt
import numpy as np

x = np.linspace(0, 20, 100)
y = np.exp(x)

plt.plot(x, y)
plt.xlabel("x")
plt.ylabel("e^x")
plt.title("Exponential curve")
plt.grid(True)
plt.show()
```

## 7. Basic Calculation Using SymPy

The SymPy library in Python is used for symbolic mathematics.

### Defining a Function

```python
import sympy as sp

# Define the variables
x, y = sp.symbols('x y')

# Define the function
f = x**2*y + x*y**2

f
```

### Computing Partial Derivatives

```python
# Compute partial derivatives
df_dx = sp.diff(f, x)  # partial derivative w.r.t x
df_dy = sp.diff(f, y)  # partial derivative w.r.t y

# Display results
print("Function f(x,y)=", f)
print("partial derivative w.r.t x is :", df_dx)
print("partial derivative w.r.t y is :", df_dy)

df_dx
df_dy
```

### Evaluating a Definite Integral

```python
import sympy as sp

x = sp.symbols('x')
expr = x**2

area = sp.integrate(expr, (x, 0, 3))

print("integral is", area)  # Exact integral
```

## 8. Use SciPy to Optimize a Function

```python
from scipy.optimize import minimize

# Define the objective function
def f(x):
    return (x[0] - 3)**2 + 4

# Initial guess
x0 = [0]

# Perform the minimization
result = minimize(f, x0)

# Display result
print("Minimum value:", result.fun)
print("At x =", result.x[0])
```
Link to Colab file[Colab Link](https://colab.research.google.com/drive/1wHDol-VCXiHFuO4jcja44PUNwC08L0h1#scrollTo=Wv1vW3ujyQFq)


