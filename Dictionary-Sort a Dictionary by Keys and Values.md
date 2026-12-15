# 🔤 Dictionary-Python Program to Sort a Dictionary by Keys and Values

This Python program demonstrates how to sort a dictionary:
- Alphabetically by keys
- Alphabetically by values

---

## 🎯 Aim

To write a Python program that sorts a dictionary's:
- Keys in alphabetical order
- Values in alphabetical order

---

## 🧠 Algorithm

1. **Start the program.**
2. **Define** a dictionary with key-value pairs.
3. **Sort by Keys**:
   - Use `sorted(dictionary.items())`
   - Convert the result to a dictionary using `dict()`
4. **Sort by Values**:
   - Use `sorted(dictionary.items(), key=lambda item: item[1])`
   - Convert the result to a dictionary using `dict()`
5. **Display** the original and sorted dictionaries.
6. **End the program.**

---

## 🧪Program
Add Code here
```
student_grades = {
    "Charlie": "B",
    "Alice": "A",
    "Bob": "C",
    "Diana": "A",
}
sorted_by_keys = dict(sorted(student_grades.items()))
sorted_by_values = dict(sorted(student_grades.items(), key=lambda item: item[1]))
print("Original Dictionary:", student_grades)
print("Sorted by Keys:", sorted_by_keys)
print("Sorted by Values:", sorted_by_values)
```

## Sample Output
```
Original Dictionary: {'Charlie': 'B', 'Alice': 'A', 'Bob': 'C', 'Diana': 'A'}
Sorted by Keys: {'Alice': 'A', 'Bob': 'C', 'Charlie': 'B', 'Diana': 'A'}
Sorted by Values: {'Alice': 'A', 'Diana': 'A', 'Charlie': 'B', 'Bob': 'C'}
```

## Result
```
The program defines a dictionary, sorts it in ascending alphabetical order by keys using sorted(dictionary.items()) and by values using key=lambda item: item[1], converts both sorted results back into dictionaries with dict(), and displays the original alongside both sorted dictionaries.
```

