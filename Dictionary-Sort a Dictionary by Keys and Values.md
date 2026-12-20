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
dictionary = {'b': 40, 'a': 20, 'd': 10, 'c': 30}

print("Original dictionary:", dictionary)

# Sort by keys
sort_keys = dict(sorted(dictionary.items()))
print("Sorted by keys:", sort_keys)

# Sort by values
sort_values = dict(sorted(dictionary.items(), key=lambda item: item[1]))
print("Sorted by values:", sort_values)
```


## Sample Output
<img width="602" height="80" alt="image" src="https://github.com/user-attachments/assets/b433f679-96fb-4ad5-a463-b97efa0a93b8" />

## Result

Thus,To write a Python program that sorts a dictionary's:
- Keys in alphabetical order
- Values in alphabetical order
is done.
