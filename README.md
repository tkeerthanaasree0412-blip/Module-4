## Name : Keerthanaa Sree T
## Reg No.: 212226040265

# Classes and Objects in Python: Calculate the Area of a Circle

## 🎯 Aim
To write a Python program that calculates the **area of a circle** based on the radius provided by the user. This program uses a class named `cse` and a method `mech` to perform the calculation.

## 🧠 Algorithm
1. **Get user input**: Take the radius of the circle as input from the user.
2. **Define the class**: Create a class named `cse`.
3. **Define the method**: Inside the class, define the method `mech` to calculate the area of the circle using the formula:  
   Area = pi *r^2 
4. **Execute the program**: Create an object of the class and call the method with the radius value.

## 🧾 Program

```python
import math


class cse:
    def mech(self, r):
        area = math.pi * (r ** 2)
        print(f"Area of the circle: {area:.2f}")


radius = float(input("Enter the radius of the circle: "))
obj = cse()
obj.mech(radius)
```


## Output

<img width="440" height="161" alt="image" src="https://github.com/user-attachments/assets/cd78a3a3-b050-4224-8289-40e5a1781c05" />


## Dictionary Operations in Python: Merging Two Dictionaries

## 🎯 Aim
To write a Python program that merges **two dictionaries** and combines their key-value pairs.

## 🧠 Algorithm
1. Define two dictionaries `dict1` and `dict2` with some key-value pairs.
2. Define a function `merge()` that merges the two dictionaries using the `**` unpacking operator.
   - The merged result will combine keys from both dictionaries. If a key exists in both, the value from `dict2` will overwrite that from `dict1`.
3. Call the `merge()` function and print the merged dictionary.

## 🧾 Program

```python
dict1 = {'a': 1, 'b': 2}
dict2 = {'b': 3, 'c': 4}


def merge():
    return {**dict1, **dict2}


merged_dict = merge()
print("Merged dictionary:", merged_dict)
```

## Output
<img width="562" height="135" alt="image" src="https://github.com/user-attachments/assets/3de68176-50d5-41e3-a6aa-477ba7e8df81" />

## Result
The program merges `dict1` and `dict2` using the `**` dictionary unpacking operator and prints the result.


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

```python
dictionary = {'cherry': 'red', 'apple': 'green', 'banana': 'yellow', 'blueberry': 'blue'}

sorted_by_keys = dict(sorted(dictionary.items()))
sorted_by_values = dict(sorted(dictionary.items(), key=lambda item: item[1]))

print("Original dictionary:", dictionary)
print("Sorted by keys:", sorted_by_keys)
print("Sorted by values:", sorted_by_values)
```

## Sample Output

<img width="931" height="282" alt="image" src="https://github.com/user-attachments/assets/a1c30c3a-9f93-4793-9349-7fc8f490e487" />

## Result
The program sorts the dictionary alphabetically by keys and by values and displays the results.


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


# File Handling in Python: Count Lines Not Starting with 'T'

## 🎯 Aim
To write a Python program that counts the number of lines in a text file `story.txt` that do **not** start with the alphabet `'T'`.

## 🧠 Algorithm
1. Open the file `story.txt` in **read mode**.
2. Initialize a counter `count` to zero.
3. Iterate through each line of the file:
   - Check if the first character of the line is **not** `'T'`.
   - If the line does not start with `'T'`, increment the `count` by 1.
4. After processing all lines, print the `count` value, which represents the number of lines that do not start with `'T'`.

## 🧾 Program
```python
from pathlib import Path

story_path = Path(__file__).parent / "story.txt"
count = 0

with open(story_path, "r", encoding="utf-8") as file:
    for line in file:
        if not line.startswith("T"):
            count += 1

print("Number of lines not starting with 'T':", count)
```

## Output
<img width="419" height="123" alt="image" src="https://github.com/user-attachments/assets/300dff89-63bd-4670-a84f-e4bfd26790b5" />

## Result
The program reads `story.txt` and counts the number of lines that do not start with `'T'`.

## Result
The program creates an instance of class `cse` and calculates the area of the circle using the `mech` method.
