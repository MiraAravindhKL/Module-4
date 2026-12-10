# Exception Handling in Python: Avoiding Index Errors

## 🎯 Aim
To write a Python program that handles an `IndexError` when trying to access an element outside the valid range of a list.

## 🧠 Algorithm
1. Create a list named `list1` containing some integer elements.
2. Use a `try` block to access an index that is outside the list's range.
3. If an `IndexError` occurs, handle it in the `except` block.
4. Display a helpful message when the invalid index is accessed.

## 🧾 Program
```python
list1 = [10, 20, 30, 40, 50]

try:
    print("Element:", list1[5])
except IndexError:
    print("You're out of list range")
```

## Output
```text
You're out of list range
```

## Result
Thus, the Python program to handle an `IndexError` using a `try-except` block was executed successfully.
