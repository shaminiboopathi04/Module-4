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
dict1 = {'a': 10, 'b': 20}
dict2 = {'c': 30, 'd': 40}

def merge():
    dict3 = {**dict1, **dict2}
    return dict3

print(merge())
```


## Output
<img width="400" height="23" alt="image" src="https://github.com/user-attachments/assets/d56514a4-15c1-4f20-a2d3-cb733c5399a0" />

## Result
Thus,To write a Python program that merges **two dictionaries** and combines their key-value pairs is done.
