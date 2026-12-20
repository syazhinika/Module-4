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
my_dict = {'b': 'banana', 'a': 'apple', 'c': 'cherry'}

# Sort keys alphabetically
print("Keys in alphabetical order:")
for key in sorted(my_dict.keys()):
    print(key)

# Sort values alphabetically
print("Values in alphabetical order:")
for value in sorted(my_dict.values()):
    print(value)
```

## Sample Output
```
Keys in alphabetical order:
a
b
c

Values in alphabetical order:
apple
banana
cherry
```

## Result
The program was executed successfully, and the dictionary keys and values were sorted separately in alphabetical order.


