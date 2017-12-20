Python is a high-level scripting language for general purpose programming.

Notable organizations that use Python: Google, Wikipedia, Yahoo!, CERN, NASA

## Our first Python script

Navigate to the site below:

[Replit Python](https://repl.it/languages/python)

On the left hand side of the page, you'll see your scripting window. This is where we'll be writing and running Python code. On the right side, you'll see the output console. When running your script, any output or messages from the script will be displayed in this output console.

In the scripting window, enter the following text:

`print("Hello World!")`

Once entered, press the "Run" button at the top of the page. Do you see anything in the output console?

The 'print' function takes whatever text is between the parentheses and prints it out to the console. 

### Exercise
Can you change your script to have it print your name?

## Basic numeric operations

Python supports basic and more complex numeric operations, a few of these are listed below.

```
print(1 + 1)  # Addition
print(1 - 1)  # Subtraction
print(1 * 10) # Multiplication
print(10 / 2) # Division
print(2 ** 2) # Exponentiation (raising to a power)
print(int(10 / 3)) # Return only integer component
```
### Exercise
Can you print the sum total (addition) of all numbers from 1 to 10?

Run the following code:
`print("Total: " + 1 + 2 + 3 + 4 + 5 + 6 + 7 + 8 + 9 + 10)`
What do you see?

## Our first variable

A variable is a way to store information to make it easier to access or manipulate in the future. In Python, variables are defined using the equal sign:

`x = "Hello World!"`

Now the text "Hello World!" is stored in the variable x. Because of that, whenever we want to use the text "Hello World!" we can use x instead. Let's try that using the print function:

`x = "Hello World!"`

`print(x)`

As expected, we see "Hello World!" print to the console.

## Data types

So far, we've been working with the text "Hello World!". In Python, this text is called a 'string'. While Python is very relaxed about data types, it's still important to know the different data types and what they represent. The list below shows some of the basic data types:

```
x = "Hello World!" # x is a string
x = 'Hello World!' # x is also a string, Python can handle both single and double quotes
x = 1 # x is an integer
x = 1.0 # x is a floating point number
x = True # x is a boolean (True/False)
```

