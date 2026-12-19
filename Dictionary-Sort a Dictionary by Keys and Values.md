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
def main():
    
    dictionary = {
        "banana": "yellow",
        "apple": "red",
        "cherry": "crimson",
        "date": "brown",
    }

   
    sorted_by_keys = dict(sorted(dictionary.items()))

   
    sorted_by_values = dict(sorted(dictionary.items(), key=lambda item: item[1]))

  
    print("Original Dictionary:", dictionary)
    print("Sorted by Keys:", sorted_by_keys)
    print("Sorted by Values:", sorted_by_values)


if __name__ == "__main__":
    main()

## Sample Output
Original Dictionary: {'banana': 'yellow', 'apple': 'red', 'cherry': 'crimson', 'date': 'brown'}
Sorted by Keys: {'apple': 'red', 'banana': 'yellow', 'cherry': 'crimson', 'date': 'brown'}
Sorted by Values: {'date': 'brown', 'cherry': 'crimson', 'apple': 'red', 'banana': 'yellow'}
## Result
The Python program successfully sorts a dictionary alphabetically by both its keys and its values using sorted() and dict(), and displays the original dictionary alongside both sorted dictionaries.
