The goal for lab one is to review some basic codes in Python.  We practiced:
   *  Python syntax
   *  markdown
   *  formatted printing
   *  list
   *  loops
   *  conditionals
   *  functions
   *  basic plotting

1. In Python syntax, we fixed some basic codes with order or missing character issues.

2. In markdown, we reviewed how to leave marks in our colab file.  We can use this text function to leave reminders or explanation for our code.

3. In formatted printing, we learned how to set our results with the amount of digits that we want.  The basic code for this section is:
```python
function = 10/3
print(f"{function:.2f}")
```
Where:.2f will save our result into 2 decimal places.  If we want to change the decimal, we just need to change the number.

4. In list, we learned how to create a list in Python, how to select a certain entry, the number of entries, the length of an entry, and how to add an entry into an existing list.  An interesting thing we learned is to create a list of two lists.  The code is:
```python
lists = [[],[]]

lists[0].append('One')
lists[0].append('Two')
lists[0].append('Three')
lists[1].append(1)
lists[1].append(2)
lists[1].append(3)

print(lists)
```
we just need to create a list with two more pairs of brackets in it and assign them in numerical number.

5. 