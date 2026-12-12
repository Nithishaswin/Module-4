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
   - Use `sorted(dictionary)` to get the keys in alphabetical order.
   - Loop through the sorted keys and add each key and its value to a new dictionary.
4. **Sort by Values**:
   - Use `sorted(dictionary.values())` to get the values in alphabetical order.
   - For each sorted value, find the matching key and add the pair to a new dictionary.
5. **Display** the original and sorted dictionaries.
6. **End the program.**

---

## 🧪 Program

```python
data = {'banana': 'yellow', 'apple': 'red', 'grape': 'purple', 'cherry': 'maroon'}

sorted_by_keys = {}
for key in sorted(data):
    sorted_by_keys[key] = data[key]

sorted_by_values = {}
for value in sorted(data.values()):
    for key in data:
        if data[key] == value:
            sorted_by_values[key] = value

print("Original dictionary:", data)
print("Sorted by keys:", sorted_by_keys)
print("Sorted by values:", sorted_by_values)
```

## 📤 Sample Output

```text
Original dictionary: {'banana': 'yellow', 'apple': 'red', 'grape': 'purple', 'cherry': 'maroon'}
Sorted by keys: {'apple': 'red', 'banana': 'yellow', 'cherry': 'maroon', 'grape': 'purple'}
Sorted by values: {'cherry': 'maroon', 'grape': 'purple', 'apple': 'red', 'banana': 'yellow'}
```

## ✅ Result

The Python program to sort a dictionary by its keys and by its values using loops was written and executed successfully.
