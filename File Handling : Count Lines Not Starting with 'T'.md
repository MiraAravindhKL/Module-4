# File Handling in Python: Count Lines Not Starting with 'T'

## 🎯 Aim
To write a Python program that counts the number of lines in a text file named `story.txt` that do not start with the uppercase letter `T`.

## 🧠 Algorithm
1. Create a text file named `story.txt` in the same folder as the Python program.
2. Open the file in read mode using a `with` statement.
3. Initialize a counter named `count` to zero.
4. Read the file one line at a time.
5. If a line does not start with `T`, increase the counter by one.
6. Display the final count.

## 🧾 Program
```python
count = 0

with open("story.txt", "r") as file:
    for line in file:
        if not line.startswith("T"):
            count += 1

print("Number of lines not starting with 'T':", count)
```

## Sample Input File: `story.txt`
Create a file named `story.txt` with the following content:

```text
The sun is shining.
A bird is singing.
Trees are green.
It is a beautiful day.
The sky is blue.
```

## Output
```text
Number of lines not starting with 'T': 2
```

## Result
Thus, the Python program to count the lines in a text file that do not start with the uppercase letter `T` was executed successfully.
