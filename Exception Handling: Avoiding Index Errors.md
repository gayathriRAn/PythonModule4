# Exception Handling in Python: Avoiding Index Errors

## 🎯 Aim
To write a Python program that handles an **IndexError** when trying to access an element beyond the available range of a list.

## 🧠 Algorithm
1. Define a list `list1` with some integer elements.
2. Use a **try-except** block:
   - In the `try` block, attempt to access an index that is out of range (e.g., `list1[5]`).
   - In the `except` block, catch the error and print a custom message `"You're out of list range"`.
3. Print the result based on whether the index access succeeds or fails.

## 🧾 Program
Add code here
```
list1 = [10, 20, 30, 40]
try:
  element = list1[5]
  print(f"Success: Element at index 5 is {element}")
except IndexError:
  print("You're out of list range")
```

## Output
You're out of list range
## Result
```
When list1[5] is accessed on a 4-element list (indices 0–3), Python raises an IndexError. The except IndexError block catches it and prints "You're out of list range" instead of crashing the program, while a valid index (such as list1[2]) prints the retrieved value and succeeds.
```
