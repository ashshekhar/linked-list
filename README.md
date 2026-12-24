# Linked list

A singly linked list in Python, written as a lab for CMPSC 132 at Penn State.

## Methods

| Method | What it does |
|---|---|
| `addFirst(e)` | Adds to the front |
| `addLast(e)` | Adds to the end |
| `add(index, e)` | Inserts at an index |
| `removeFirst()` | Removes the first element |
| `removeLast()` | Removes the last element |
| `remove(index)` | Removes the element at an index |
| `get(index)` | Returns the element at an index |
| `getSize()` | Returns the number of elements |
| `clear()` | Empties the list |

## Use it

```python
from CMPSC132_Lab6_Shekhar import LinkedList

numbers = LinkedList()
numbers.addFirst(1)
numbers.addLast(2)
print(numbers.getSize())  # 2
```
