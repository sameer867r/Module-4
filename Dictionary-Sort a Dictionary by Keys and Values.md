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
```
my_dict = {'b': 20, 'a': 40, 'd': 10, 'c': 30}
sort_keys = dict(sorted(my_dict.items()))
sort_values = dict(sorted(my_dict.items(), key=lambda item: item[1]))
print("Original Dictionary:", my_dict)
print("Dictionary sorted by keys:", sort_keys)
print("Dictionary sorted by values:", sort_values)
```
## Sample Output
<img width="1116" height="183" alt="image" src="https://github.com/user-attachments/assets/3cd03a5b-0b0d-4e78-8f43-3bbd43fb6a98" />

## Result

