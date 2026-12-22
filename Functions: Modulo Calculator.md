# Functions in Python: Modulo Calculator

## 🎯 Aim
To write a Python program that defines a function which accepts two values and returns their **modulo** using the `%` operator.


## 🧠 Algorithm
1. Define a function called `result` that takes two arguments `a` and `b`.
2. Inside the function, compute the modulo using `a % b`.
3. Print the result of the modulo operation.
4. Get two integer inputs from the user.
5. Call the `result` function with the user-provided values.

Here is the Python program following the algorithm in your file:

```python
# Define the function to calculate and print the modulo
def result(a, b):
    modulo_value = a % b
    print(f"The modulo of {a} and {b} is: {modulo_value}")

# Get two integer inputs from the user
num1 = int(input("Enter the first number: "))
num2 = int(input("Enter the second number: "))

# Call the result function with the user-provided values
result(num1, num2)

```

### Example Output

```text
Enter the first number: 10
Enter the second number: 3
The modulo of 10 and 3 is: 1

```

* **`def result(a, b):`** defines the function accepting two arguments as specified in your algorithm.
* **`a % b`** calculates the remainder when `a` is divided by `b`.
* **`int(input(...))`** captures the user's input and converts it into an integer so the modulo operator can be applied.
