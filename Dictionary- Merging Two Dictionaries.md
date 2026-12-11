## Dictionary Operations in Python: Merging Two Dictionaries

## 🎯 Aim
To write a Python program that merges **two dictionaries** and combines their key-value pairs.

## 🧠 Algorithm
1. Define two dictionaries `dict1` and `dict2` with some key-value pairs.
2. Define a function `merge()` that merges the two dictionaries using the `**` unpacking operator.
   - The merged result will combine keys from both dictionaries. If a key exists in both, the value from `dict2` will overwrite that from `dict1`.
3. Call the `merge()` function and print the merged dictionary.

## 🧾 Program
```
dict1 = {"name":"raj","age":18,"department":"cse","mark":85}
dict2 ={"id":101,"name":"Rahul","salary":25000,"department":"IT"}
def merge(dict1,dict2):
   dict3 = {**dict1, **dict2}
   return dict3
print(merge(dict1,dict2))
``` 

## Output
<img width="1896" height="120" alt="image" src="https://github.com/user-attachments/assets/6e42d32e-d2b2-4a2a-9ef3-f2b9d6308e93" />

## Result
