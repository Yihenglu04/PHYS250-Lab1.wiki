The goal for lab one is to review some basic codes in Python.  We practiced:
   *  Python syntax
   *  markdown
   *  formatted printing
   *  list
   *  loops
   *  conditionals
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

5. In loops, we reviewed two types of Python loops, the for loop and the while loop.  The while loop is more like that it sets a condition for the data, and the for loop is more like it circles the data, and then processes the program.

6.  In conditions, we learned how to use Python to compare two numbers.  If we combine the loop with the condition, we can also write a program to find out where the difference between the two inputs.
```python
x = "00000000000000000000000000000000000000000000000000"
y = "00000000000000000000000000000000000000000000O00000"
if x==y:
  print("They are equal")
else:
  print("They are not equal")
  for i in range(len(x)):
    if x[i] != y[i]:
      print(f"Difference at index {i}: x = '{x[i]}', y = '{y[i]}'")
```

7. In basic plotting, we plot three graphs together, to demonstrate the relationship between time, acceleration, velocity, and position.
```python
time = np.linspace(0,5.07,100)
accelaration = -9.81*np.ones(len(time))
velosity = 15+time*accelaration
position = 50+15*time+1/2*accelaration*time**2
plt.figure(figsize = (6,14))
plt.subplot(3,1,1)
plt.plot(time,accelaration)
plt.xlabel("Time (s)")
plt.ylabel("Acceleration (m/s^2)")
plt.title("Acceleration vs. Time")
plt.subplot(3,1,2)
plt.plot(time,velosity)
plt.xlabel("Time (s)")
plt.ylabel("Velosity (m/s)")
plt.title("Velosity vs. Time")
plt.subplot(3,1,3)
plt.plot(time,position)
plt.xlabel("Time (s)")
plt.ylabel("Position (m)")
plt.title("Position vs. Time")
```

![Time](https://github.com/user-attachments/assets/4346e20c-5a9c-4300-893d-48ddac7a9b49)
