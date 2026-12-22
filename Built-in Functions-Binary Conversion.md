# Built-in Functions -Binary Conversion Using Built-in Functions in Python

## 🎯 Aim
To write a Python program to convert the number **16** into its **binary representation** using built-in Python functions.

## 🧠 Algorithm
1. Assign the value `16` to a variable `a`.
2. Use the built-in `bin()` function to convert the number to binary.
3. Print the result.


Here is the Python program following the algorithm in your file:

```python
# Assign the value 16 to variable 'a'
a = 16

# Convert the number to binary using the built-in bin() function
binary_result = bin(a)

# Print the result
print(binary_result)

```

### Output

```text
0b10000

```

* **`bin(a)`** converts the integer `16` into its binary string representation.
* The **`0b`** prefix is added automatically by Python to indicate that the string is a binary number.

### Tip: Output Without the `0b` Prefix

If you only want `10000` in the output, you can slice off the first two characters or use `format()`:

```python
print(bin(16)[2:])      # Output: 10000
print(format(16, 'b'))  # Output: 10000

```
