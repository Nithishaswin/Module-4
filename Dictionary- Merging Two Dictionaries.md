## Dictionary Operations in Python: Merging Two Dictionaries

## 🎯 Aim
To write a Python program that merges **two dictionaries** and combines their key-value pairs.

## 🧠 Algorithm
1. Define two dictionaries `dict1` and `dict2` with some key-value pairs.
2. Define a function `merge()` that takes both dictionaries as arguments.
   - Create an empty dictionary `result` and add all items from `dict1` to it.
   - Loop through each key-value pair in `dict2` and add it to `result`. If a key exists in both, the value from `dict2` will overwrite that from `dict1`.
3. Call the `merge()` function and print the merged dictionary.

## 🧾 Program

```python
dict1 = {'a': 1, 'b': 2, 'c': 3}
dict2 = {'c': 4, 'd': 5, 'e': 6}

def merge(d1, d2):
    result = {}
    for key in d1:
        result[key] = d1[key]
    for key in d2:
        result[key] = d2[key]
    return result

print("Merged dictionary:", merge(dict1, dict2))
```

## 📤 Output

```text
Merged dictionary: {'a': 1, 'b': 2, 'c': 4, 'd': 5, 'e': 6}
```

## ✅ Result
The Python program to merge two dictionaries using loops was written and executed successfully. The key `'c'` appears in both dictionaries, so its value from `dict2` (4) overwrote the value from `dict1` (3).
