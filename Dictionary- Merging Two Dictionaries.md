# Dictionary Operations in Python: Merging Two Dictionaries

## 🎯 Aim
To write a Python program that merges two dictionaries and combines their key-value pairs.

## 🧠 Algorithm
1. Define two dictionaries named `dict1` and `dict2`.
2. Define a function named `merge()` that accepts both dictionaries.
3. Use the dictionary unpacking operator (`**`) to combine them.
4. If a key is present in both dictionaries, the value from the second dictionary replaces the value from the first.
5. Return and display the merged dictionary.

## 🧾 Program
```python
def merge(dict1, dict2):
    merged_dict = {**dict1, **dict2}
    return merged_dict

dict1 = {"a": 1, "b": 2, "c": 3}
dict2 = {"c": 30, "d": 4, "e": 5}

result = merge(dict1, dict2)

print("Merged dictionary:", result)
```

## Output
```text
Merged dictionary: {'a': 1, 'b': 2, 'c': 30, 'd': 4, 'e': 5}
```

## Result
Thus, the Python program to merge two dictionaries using the dictionary unpacking operator was executed successfully.
