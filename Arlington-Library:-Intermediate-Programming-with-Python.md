## 1. Functions
We discussed functions in the previous course but they're worth revisiting 

## 1. Lists 
A list in Python is like a variable, but instead of storing a single value it stores multiple values. Lists are defined using the square brackets as seen below:

`test_list = []`

In this case, since there's nothing inside the square brackets the list is empty. In order for the list to have values, we can add values when we define it:

`test_list = ['a', 'b', 'c']`

Now we have a list that contains the letters 'a', 'b', and 'c'. To get information out of a list, you simply use the name of the list and the position in the list that we want. One important thing to understand about Python is that when referencing item's in a list, Python starts counting at zero rather than one. This means, to get the first item in our list, we use the code:

`first_item = test_list[0]`

The number 0 in the square brackets indicate that we want the first item in the list. Some additional examples are shown below.

```
print(test_list[0]) # This will print 'a', because 'a' is the first item in the list
print(test_list[1]) # This will print 'b', because 'b' is the second item in the list
print(test_list[2]) # This will print 'c', because 'c' is the third item in the list
```

In order to determine the number of items in a list, we can use the 'len' function:

`print(len(test_list))`

We see that the length of 3 is printed.

### 1.1 Altering Lists

Lists can be populated with data when they are created as we saw above, but it's also possible to add data to lists after they've been created. The list below shows a few functions that are useful for altering lists:

```
test_list.append('d') # Add an item to the end of the list
test_list.remove('a') # Remove an item from the list
test_list.insert(0, 'a') # Insert an item into a list, where the first input is the index to insert the item
```

A full list of functions can be found on the Python website [here](https://docs.python.org/2.7/tutorial/datastructures.html)

## String functions

## Advanced loops (for loops)

## Dictionaries

## Exception Handling

## File input/output

## User defined functions

## Databases

## Data analysis