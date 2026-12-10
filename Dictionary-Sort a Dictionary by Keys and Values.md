# Dictionary: Python Program to Sort a Dictionary by Keys and Values

## 🎯 Aim
To write a Python program that sorts a dictionary alphabetically by its keys and by its values.

## 🧠 Algorithm
1. Define a dictionary containing key-value pairs.
2. Use `sorted(dictionary.items())` to sort the items by keys.
3. Convert the sorted items back into a dictionary using `dict()`.
4. Use `sorted(dictionary.items(), key=lambda item: item[1])` to sort the items by values.
5. Convert the result back into a dictionary and display both sorted dictionaries.

## 🧪 Program
```python
my_dict = {"banana": 3, "apple": 5, "cherry": 1}

sorted_by_keys = dict(sorted(my_dict.items()))
sorted_by_values = dict(
    sorted(my_dict.items(), key=lambda item: item[1])
)

print("Original dictionary:", my_dict)
print("Dictionary sorted by keys:", sorted_by_keys)
print("Dictionary sorted by values:", sorted_by_values)
```

## Sample Output
```text
Original dictionary: {'banana': 3, 'apple': 5, 'cherry': 1}
Dictionary sorted by keys: {'apple': 5, 'banana': 3, 'cherry': 1}
Dictionary sorted by values: {'cherry': 1, 'banana': 3, 'apple': 5}
```

## Result
Thus, the Python program to sort a dictionary by keys and values was executed successfully.
