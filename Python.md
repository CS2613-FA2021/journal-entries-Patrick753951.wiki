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
    ```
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

   ```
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
    x = 1a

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
    x = complex(1a)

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

