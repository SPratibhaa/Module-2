# Functions in Python: Modulo Calculator

## 🎯 Aim
To write a Python program that defines a function which accepts two values and returns their **modulo** using the `%` operator.


## 🧠 Algorithm
1. Define a function called `result` that takes two arguments `a` and `b`.
2. Inside the function, compute the modulo using `a % b`.
3. Print the result of the modulo operation.
4. Get two integer inputs from the user.
5. Call the `result` function with the user-provided values.

 ```markdown
## 💻 Program

```python
def result(a, b):
    return a % b

num1 = int(input("Enter the first number: "))
num2 = int(input("Enter the second number: "))

modulo_value = result(num1, num2)
print(f"The modulo of {num1} and {num2} is: {modulo_value}")

```

## 📤 Output

```text
Enter the first number: 10
Enter the second number: 3
The modulo of 10 and 3 is: 1

```

## ✅ Result

The Python program successfully defines a function that accepts two values and returns their modulo using the `%` operator.

```

```
