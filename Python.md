# What is Python
 - python was released in 1991 by Guido van Rossum
 - Python is widely used for
   - web development 
   - software development 
   - mathematics
   - system scripting

# Syntax
 ## How to execute
  - Python can executed in command line
    ```python
     >>> print("Hello, World!")
    ```
  - Python also can using the .py file extension, and running it in the Command Line
    ```
     C:\file\Python hello.py
    ```

 ## Indentation
  - Python use Indentation to indicate the block of code
   ```
    if a > b:
      print("hello world!")
   ```

 ## Variable
  - variable is use to store data value.
  - variables are created when assign a value to it

  ### Variable name
   - must start with a letter or the underscore character
   - cannot start with a number
   - can only contain alpha-numeric characters and underscores (A-z, 0-9, and _ )
   - Variable names are case-sensitive

   ```python
    myvar = "John"
    my_var = "John"
    _my_var = "John"
    myVar = "John"
    MYVAR = "John"
    myvar2 = "John"
   ```

   - There are some illegal variable names
   ```
    2myvar = "John"
    my-var = "John"
    my var = "John"
   ```

  ### How to create a variable
  - In python, there are no command to declare a variable.
  ```
    x = 1
    y = "hello"
    z = 1.5
  ```

  - Variables do not need to be declared with any particular type, and can even change type after they have been set.
   ```
     x = 1
     x = "Hello"
   ```

  - We can use function type() to get the type of variable
   ```
     x = 1
     print(type(x))
     x = "hello"
     print(type(x))
   ```

  - Variable names are case-sensitive.
   ```
     a = 1
     A = "hello"
     # a and A are two different variables
   ```
  
   ### How to create multiple variable

   - Python can assign values to multiple variables in one line
     ```
      x, y, z = "A", "B", "C"
     ```

   - Python also can assign the same value to multiple variables in one line
     ```
      x = y = z = "A"
     ```

  ## Comments
   - one line comments start with a octothorpe

    ```
     # comment example 1
     print("Example 1")
 
     # This another example
     # comment example 2
     print("Example 2")
    ```

   - multiple comments 
      We can use a multiline string (triple quotes) in the code and place your comment inside it
     
    ```
     """
     comments line 1
     comments line 2
     comments line 3
     """
     print("Example 3")
       
    ```

# Operators
 - Python divides the operators in the following groups:
    1. Arithmetic operators
    2. Assignment operators
    3. Comparison operators
    4. Logical operators
    5. Identity operators
    6. Membership operators
    7. Bitwise operators

 ## Arithmetic Operators
   - Arithmetic operators are used with numeric values to perform common mathematical operations:
   - +: And
   - -: Subtraction
   - *: Multiplication
   - /: Division
   - %: Modulus
   - **: Exponentiation
   - //: Floor division

 ## Assignment Operators
   - Assignment operators are used to assign values to variables:
   - =
   - +=
   - -=
   - *=
   - /=
   - %=
   - //=
   - **=
   - &=
   - |=
   - ^=
   - >>=
   - <<=

 ## Comparison Operators
   - Comparison operators are used to compare two values:
   - ==: Equal
   - !=: Not equal
   - >: Greater than
   - <: Less than
   - >=: Greater than or equal to
   - <=: Less than or equal to
 
 ## Logical Operators
   - and: Returns True if both statements are true
   - or: Returns True if one of the statements is true
   - not: Reverse the result, returns False if the result is true
 
 ## Identity Operators
   - Identity operators are used to compare the objects, not if they are equal, but if they are actually the same object, with the same memory location:
   - is: Returns True if both variables are the same object
   - is not: Returns True if both variables are not the same object

 ## Membership Operators
   - Membership operators are used to test if a sequence is presented in an object:
   - in: Returns True if a sequence with the specified value is present in the object
   - not in: Returns True if a sequence with the specified value is not present in the object

 ## Bitwise Operators
   - Bitwise operators are used to compare (binary) numbers:
   - &: AND
   - |: OR
   - ^: XOR
   - ~: NOT
   - <<: Zero fill left shift
   - >>: Signed right shift

# Data Type

 ## Kind of data types
  1. Text Type: str
  2. Numeric Types: int, float, complex
  3. Sequence Types: list, tuple, range
  4. Mapping Type: dict
  5. Set Types: set, frozenset
  6. Boolean Type: bool
  7. Binary Types: bytes, bytearray, memoryview

 - Set the data type
   ```
    # str
    x = "Hello World" 

    # int
    x = 5

    # float
    x = 1.5

    # complex
    x = 1j

    # list
    x = ["apple", "banana", "orange"]

    # tuple
    x = ("apple", "banana", "orange")

    # range
    x = range(5)

    # dict
    x = {"name" : "wang", "age" : "18"}

    # set
    x = {"apple", "banana", "orange"}

    # frozenset
    x = frozenset({"apple", "banana", "orange"})

    # bool
    x = True
 
    # byte
    x = a"Hello"

    # bytearray
    x = bytearray(5)

    # memoryview
    x = x = memoryview(bytes(5))
   ```
  - set the special data type
   ```
    # str
    x = str("Hello World" )

    # int
    x = int(5)

    # float
    x = float(1.5)

    # complex
    x = complex(1j)

    # list
    x = list(["apple", "banana", "orange"])

    # tuple
    x = tuple(("apple", "banana", "orange"))

    # range
    x = range(5)

    # dict
    x = dict("name" : "wang", "age" : "18")

    # set
    x = set(("apple", "banana", "orange"))

    # frozenset
    x = frozenset(("apple", "banana", "orange"))

    # bool
    x = bool(1)
 
    # byte
    x = byte(a"Hello")

    # bytearray
    x = bytearray(5)

    # memoryview
    x = x = memoryview(bytes(5))
   ```
 - Getting the Data Type
  -- Getting the data type of any object by using the function: type()
   ```
     x = 5
     print(type(x))
    ```

 ## Number
  - There are three numeric types in Python:
   1. int
   2. float
   3. complex

  - Numeric types variables are created when assign a value 
   ```
    a = 1    # int
    b = 2.8  # float
    c = 1j   # complex
   ```

  ### Int
   - Int(integer) is a whole number, positive or negative, without decimals
   - unlimited length.

  ### Float
   - Float(floating point number) is a number, positive or negative, containing one or more decimals.
   - Float can also be scientific numbers with an "e" to indicate the power of 10.
     ```
     x = 35e3
     y = 12e4
     z = -87.7e100
     ```

  ### Complex
   - Complex numbers are written with a "j" as the imaginary part:
     ```
     x = 3+5j
     y = 5j
     z = -5j
     ```

  ### Random Number
   - Python does not have a random() function to make a random number
   - Python has a built-in module called random that can be used to make random numbers
   - When use we need to import random module first
     ```
     import random

     print(random.randrange(1, 10))
     ```

  ### Number type Conversion
   - You can convert from one type to another with the int(), float(), and complex() methods
   - Cannot convert complex numbers into another number type
     ```
      x = 1    # int
      y = 2.3  # float
      z = 4j   # complex
  
      #convert from int to float:
      a = float(x)

      #convert from float to int:
      b = int(y)

      #convert from int to complex:
      c = complex(x)

      print(a)
      print(b)
      print(c)

      print(type(a))
      print(type(b))
      print(type(c))
     ```

  ### Python Casting
   - Python is an object-orientated language, and as such it uses classes to define data types, including its primitive types.
   - Casting in python is therefore done using constructor functions:

      1. int(): constructs an integer number from an integer literal, a float literal (by removing all decimals), or a string literal (providing the string represents a whole number)
        ```
         x = int(1)   
         y = int(2.8) 
         z = int("3") 

         print(x) # x will be 1
         print(y) # y will be 2
         print(z) # z will be 3
        ```

      2. float(): constructs a float number from an integer literal, a float literal or a string literal (providing the string represents a float or an integer)
        ```
          x= float(1)     
          y = float(2.8)   
          z = float("3")   
          w = float("4.2") 

          print(x) # x will be 1.0
          print(y) # y will be 2.8
          print(z) # z will be 3.0
          print(w) # w will be 4.2
        ```

       3. str(): constructs a string from a wide variety of data types, including strings, integer literals and float literals
        ```
         x = str("s1") 
         y = str(2)    
         z = str(3.0)  

         print(x) # x will be 's1'
         print(y) # y will be '2'
         print(z) # z will be '3.0'
        ```
  ## String
   - Strings in python are surrounded by either single quotation marks, or double quotation marks.
   - 'hello' is the same as "hello".
   - You can display a string literal with the print() function:
     ```
      print("Hello")
      print('Hello')
     ```

   ### How to assign string to a variable
   - Assigning a string to a variable is done with the variable name followed by an equal sign and the string

   ### Multiline strings
   - we can assign a multiline string to a variable by using three quotes or three single quotes
     ```
      x = """My name is Patrick
      I come from China
      Thanks."""
      print(x)

      y = '''My name is Patrick
      I come from China
      Thanks.'''
      print(y)
     ```

   ### Strings is array
   - Like many other popular programming languages, strings in Python are arrays of bytes representing unicode characters.
   - However, Python does not have a character data type, a single character is simply a string with a length of 1.
   - Square brackets can be used to access elements of the string.

     #### Looping Through a String
      ```
        for x in "banana":
         print(x)
      ```
   
   ### String Length
   - To get the length of a string, use the len() function.
     ```
      x = 'Hello'
      print(len(x))
     ```

   ### Check String
   - To check if a certain phrase or character is present in a string, we can use the keyword in.
     ```
      txt = "The best things in life are free!"
      if "free" in txt:
       print("Yes, 'free' is present.")
     ```
   
   - To check if a certain phrase or character is NOT present in a string, we can use the keyword not in.
     ```
      txt = "The best things in life are free!"
      if "expensive" not in txt:
       print("No, 'expensive' is NOT present.")
     ```

   ### Slicing Strings
   - We can return a range of characters by using the slice syntax.
   - Specify the start index and the end index, separated by a colon, to return a part of the string.
     ```
      x = "Hello, World!"
      # Get the characters from position 2 to position 5 (not included)
      # The output is：llo
      print(x[2:5]) 
     ```
    
   #### Slice From the Start
   - By leaving out the start index, the range will start at the first character
     ```
      x = "Hello, World!"
      # Get the characters from the start to position 5 (not included):
      # The output is：Hello
      print(x[:5]) 
     ```

   #### Slice To the End
   - By leaving out the end index, the range will go to the end
     ```
     x = "Hello, World!"
     # Get the characters from position 2, and all the way to the end:
     # The output is: llo, World!
     print(x[2:])
     ```

   #### Negative Indexing
   - Use negative indexes to start the slice from the end of the string
     ```
      b = "Hello, World!" 
      # The output is: orl
      print(b[-5:-2])
     ```

   ### Modify Strings
   - Python has a set of built-in methods that you can use on strings.

   #### Upper Case
   - The upper() method returns the string in upper case
     ```
      a = "Hello, World!"
      # returns "HELLO, WORLD!"
      print(a.upper())
     ```

   #### Lower Case
   - The lower() method returns the string in lower case
     ```
      a = "Hello, World!"
      # returns "hello, world!"
      print(a.lower())
     ```
  
   #### Remove Whitespace
   - The strip() method removes any whitespace from the beginning or the end
     ```
      a = " Hello, World! "
      # returns "Hello, World!"
      print(a.strip()) 
     ```
 
   #### Replace String
   - The replace() method replaces a string with another string
     ```
      a = "Hello, World!"
      # returns "Jello, World!"
      print(a.replace("H", "J"))
     ```

   #### Split String
   - The split() method returns a list where the text between the specified separator becomes the list items.
   - The split() method splits the string into substrings if it finds instances of the separator
     ```
      a = "Hello, World!"
      # returns ['Hello', ' World!']
      print(a.split(","))
     ```

   ### String Concatenation
   - To concatenate, or combine, two strings you can use the + operator.
     ```
      a = "Hello"
      b = "World"
      c = a + b
      print(c)
     ```

   - To add a space between them, add a " "
     ```
      a = "Hello"
      b = "World"
      c = a + " " + b
      print(c)
     ```

   ### String Format
   - in the Python Variables chapter, we cannot combine strings and numbers by "+"
   - But we can combine strings and numbers by using the format() method!
   - The format() method takes the passed arguments, formats them, and places them in the string where the placeholders {} are
     ```
      age = 36
      txt = "My name is Patrick, and I am {}"
      # The output is: My name is Patrick, and I am 36
      print(txt.format(age))
     ```

   - The format() method takes unlimited number of arguments, and are placed into the respective placeholders:
     ```
      quantity = 3
      itemno = 567
      price = 49.95
      myorder = "I want {} pieces of item {} for {} dollars."
      # The output is: I want 3 pieces of item 567 for 49.95 dollars.
      print(myorder.format(quantity, itemno, price))
     ```
   - We can use index numbers {0} to be sure the arguments are placed in the correct placeholders:
     ```
      quantity = 3
      itemno = 567
      price = 49.95
      myorder = "I want to pay {2} dollars for {0} pieces of item {1}."
      # The output isL I want to pay 49.95 dollars for 3 pieces of item 567
      print(myorder.format(quantity, itemno, price))
     ```

   ### Escape Characters
   - To insert characters that are illegal in a string, use an escape character.
   - An escape character is a backslash \ followed by the character you want to insert.
   - Some of escape Characters
     1. \': Single Quote
     2. \\: Backslash
     3. \n: New Line
     4. \r: Carriage Return
     5. \t: Tab
     6. \b: Backspace
     7. \ooo: Octal value
       ```
        txt = "\110\145\154\154\157"
        # The output is: Hello
        print(txt)
       ```
     8. \xhh: Hex value
       ```
        txt = "\x48\x65\x6c\x6c\x6f"
        # The output is: Hello
        print(txt) 
       ```
