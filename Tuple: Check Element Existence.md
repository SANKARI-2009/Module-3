# Tuple in Python: Check Element Existence

## 🎯 Aim
To write a Python program that checks if the element `'n'` and the element `8` exist within a given tuple.

## 🧠 Algorithm
1. Define a tuple `x` with some letters and numbers.
2. Use the `in` operator to check if the string `'n'` exists within the tuple.
3. Use the `in` operator to check if the integer `8` exists within the tuple.
4. Print the results.

## 🧾 Program
```
x = ('a', 'n', 5, 8, 'z', 12)

has_n = 'n' in x
has_8 = 8 in x

print("Does 'n' exist in tuple x?", has_n)
print("Does 8 exist in tuple x?", has_8)
```
## Output
```
Does 'n' exist in tuple x? True
Does 8 exist in tuple x? True
```


## Result
The program defines tuple x with mixed letters and numbers, evaluates 'n' in x and 8 in x using Python's membership in operator, and prints True for both checks since both elements are present in x.
