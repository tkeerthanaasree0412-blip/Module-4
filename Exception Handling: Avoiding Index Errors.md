# Exception Handling in Python: Avoiding Index Errors

## 🎯 Aim
To write a Python program that handles an **IndexError** when trying to access an element beyond the available range of a list.

## 🧠 Algorithm
1. Define a list `list1` with some integer elements.
2. Use a **try-except** block:
   - In the `try` block, attempt to access an index that is out of range (e.g., `list1[5]`).
   - In the `except` block, catch the error and print a custom message `"You're out of list range"`.
3. Print the result based on whether the index access succeeds or fails.

## 🧾 Program

```python
list1 = [10, 20, 30, 40]

try:
    print("Element at index 5:", list1[5])
except IndexError:
    print("You're out of list range")
```


## Output

<img width="372" height="129" alt="image" src="https://github.com/user-attachments/assets/02660547-02bb-4c0d-8b2a-9f4bcbda65ff" />


## Result
The program catches the `IndexError` using `try...except` and displays `"You're out of list range"`.
